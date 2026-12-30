# A sample webhook receiver

PlatformSmith does not deploy a team's services. It sends a signed HTTPS request, and the team's own
system deploys and reports back. This file has a small program that does the team's half. Read it with
`dev-environment.md`, step 4.

It is a starting point that the team owns. The team reviews it, runs it and changes it.

## What it does

1. Checks the signature and the time of each request. A wrong or old one gets `401`.
2. Checks every value in the request against a strict pattern.
3. Writes down the operation id, so each operation runs once, also after a restart.
4. Answers `202` at once. Only then does it start the work.
5. Runs one of three scripts, without a shell, and stops it before the deadline.
6. Sends the signed result back, and tries again if PlatformSmith can't be reached.

It never logs the secret, a request or an answer. It needs Python 3.9 or newer and nothing else.

## Settings

| Variable | What it holds |
|---|---|
| `HOOK_SECRET_FILE` | Path of a file with the signing secret. Only the receiver's user may read it. |
| `STATE_DIR` | A folder that survives restarts. It keeps the operation ids and the scripts' output. |
| `SCRIPTS_DIR` | The folder with the team's three scripts: `deploy`, `reset` and `destroy`. |
| `SERVICES` | The names of the services that may be deployed, with commas between them. |
| `PS_API_URL` | The PlatformSmith API address, starting with `https://`. The callback goes there. |
| `LISTEN_HOST`, `LISTEN_PORT` | Where the receiver listens. Use a private address that only the HTTPS proxy reaches. |

## The program

Save it as `receiver.py`.

```python
#!/usr/bin/env python3
"""Receives PlatformSmith deployment webhooks, runs the team's scripts and reports the result."""
import calendar, hashlib, hmac, http.client, json, os, re, signal, subprocess, threading, time
import urllib.error, urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

with open(os.environ["HOOK_SECRET_FILE"], "rb") as f:
    SECRET = f.read().strip()
if len(SECRET) < 16:
    raise SystemExit("the signing secret is missing or too short")
STATE_DIR, SCRIPTS_DIR = os.environ["STATE_DIR"], os.environ["SCRIPTS_DIR"]
SERVICES = set(os.environ["SERVICES"].split(","))
API_URL = os.environ["PS_API_URL"].rstrip("/")

UUID = re.compile(r"[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}")
NAMESPACE = re.compile(r"(ps-[a-z0-9-]{1,56}-)?app")
CLUSTER = re.compile(r"ps-[a-z0-9-]{1,60}")
REF = re.compile(r"[A-Za-z0-9_][A-Za-z0-9._/+#@-]{0,199}")
REASON = re.compile(r"[A-Za-z0-9 .,:_/()-]{1,200}")
POD_SETTINGS = ("dns_nameserver", "metadata_gate_image", "image_pull_secret")

# ---------------------------------------------------------------------------
# YOUR DEPLOY COMMAND GOES HERE.
# Return the command as a list. No shell reads it. `refs` holds "name=ref" for
# each service the caller asked to change; every other service gets your default.
# See "What your scripts get" for the environment variables and the result file.
# ---------------------------------------------------------------------------
def your_command(action, refs):
    if action == "environment.deploy":
        return [os.path.join(SCRIPTS_DIR, "deploy"), *refs]
    if action == "environment.reset":
        return [os.path.join(SCRIPTS_DIR, "reset")]
    return [os.path.join(SCRIPTS_DIR, "destroy")]

class Refused(Exception):
    """The caller asked for something that is not allowed. The text goes into the callback."""

def signature(t, body):
    return hmac.new(SECRET, str(t).encode() + b"." + body, hashlib.sha256).hexdigest()

def verify(header, body, now=None):
    parts = dict(p.partition("=")[::2] for p in (header or "").split(","))
    t = parts.get("t", "")
    if not re.fullmatch(r"[0-9]{1,12}", t) or abs((now or time.time()) - int(t)) > 300:
        return False
    return hmac.compare_digest(signature(t, body).encode(), parts.get("v1", "").encode())

def matches(pattern, value):
    return isinstance(value, str) and pattern.fullmatch(value) is not None

def read_request(body):
    """The request, or ValueError. The error never repeats a value."""
    r = json.loads(body)
    if not isinstance(r, dict) or r.get("action") not in (
            "environment.deploy", "environment.reset", "environment.destroy"):
        raise ValueError("action")
    for member, pattern in (("operation_id", UUID), ("environment_id", UUID), ("namespace", NAMESPACE)):
        if not matches(pattern, r.get(member)):
            raise ValueError(member)
    if "cluster_name" in r and not matches(CLUSTER, r["cluster_name"]):   # only on a machine with Docker
        raise ValueError("cluster_name")
    # as seconds, for the time limit of the script
    r["deadline"] = calendar.timegm(time.strptime(str(r.get("deadline")), "%Y-%m-%dT%H:%M:%SZ"))
    return r

def read_refs(r):
    """["name=ref", ...]. Names and refs come from whoever asked for the deploy: trust neither."""
    refs = {}
    for s in r.get("services") or []:
        name, ref = s.get("name"), s.get("ref")
        if name not in SERVICES or name in refs:
            raise Refused("unknown or repeated service")
        if not matches(REF, ref) or ".." in ref:
            raise Refused("ref not allowed for " + name)
        refs[name] = ref
    return ["%s=%s" % pair for pair in refs.items()]

def run(r, refs):
    """Runs the script and returns the result for the callback."""
    base, pod = os.path.join(STATE_DIR, r["operation_id"]), r.get("pod_settings") or {}
    env = {k: v for k, v in os.environ.items() if k != "HOOK_SECRET_FILE"}
    env.update({name.upper(): pod.get(name) or "" for name in POD_SETTINGS})
    env.update(OPERATION_ID=r["operation_id"], NAMESPACE=r["namespace"], ENVIRONMENT_ID=r["environment_id"],
               SHORT_ID=r["environment_id"][:8], RESULT_FILE=base + ".result",
               CLUSTER_NAME=r.get("cluster_name", ""),
               NEW_ENVIRONMENT=str(r.get("new_environment") is True).lower(),
               CODE_RESTORED=str(r.get("code_restored") is True).lower())
    seconds = r["deadline"] - time.time() - 30   # 30 seconds to stop the script and still report
    if seconds <= 0:
        return {"status": "failed", "reason": "not enough time before the deadline"}
    with open(base + ".log", "wb") as log:
        p = subprocess.Popen(your_command(r["action"], refs), env=env, stdin=subprocess.DEVNULL,
                             stdout=log, stderr=log, start_new_session=True)
        try:
            code = p.wait(timeout=seconds)
        except subprocess.TimeoutExpired:
            for sig in (signal.SIGTERM, signal.SIGKILL):   # ask first, then force
                try:
                    os.killpg(p.pid, sig)
                    p.wait(timeout=10)
                except (OSError, subprocess.TimeoutExpired):
                    pass
            return {"status": "failed", "reason": "not finished before the deadline"}
    try:
        with open(base + ".result", encoding="utf-8") as f:
            result = json.load(f)
    except (OSError, ValueError):
        result = {}
    if code != 0:
        reason = result.get("reason")
        return {"status": "failed", "reason": reason if matches(REASON, reason) else "the script failed"}
    if r["action"] != "environment.deploy":
        return {"status": "done"}
    if not result.get("services"):
        return {"status": "failed", "reason": "the deploy script listed no services"}
    return {"status": "done", **{k: result[k] for k in ("services", "details") if k in result}}

def call_back(r, result):
    """Signed again for each try. Repeats on a server error or no answer, until the deadline."""
    body = json.dumps({"operation_id": r["operation_id"], **result}).encode()
    url, wait = "%s/api/v1/hooks/operations/%s" % (API_URL, r["operation_id"]), 1
    while True:
        t = int(time.time())
        request = urllib.request.Request(url, data=body, method="POST", headers={
            "Content-Type": "application/json", "X-PS-Signature": "t=%d,v1=%s" % (t, signature(t, body))})
        try:
            with urllib.request.urlopen(request, timeout=10) as answer:
                code = answer.status
        except urllib.error.HTTPError as e:
            code = e.code
        except (OSError, http.client.HTTPException):
            code = 0
        log(r["operation_id"], "callback %s, answer %d" % (result["status"], code))
        if (0 < code < 500 and code != 429) or time.time() + wait >= r["deadline"]:
            return
        time.sleep(wait)
        wait = min(wait * 2, 30)

def work(r):
    try:
        result = run(r, read_refs(r))
    except Refused as e:
        result = {"status": "failed", "reason": str(e)}
    except Exception as e:   # always report; the type only, because a message could hold a value
        log(r["operation_id"], "error " + type(e).__name__)
        result = {"status": "failed", "reason": "the receiver could not run the script"}
    call_back(r, result)

def log(operation_id, text):
    print(time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()), operation_id, text, flush=True)

class Receiver(BaseHTTPRequestHandler):
    timeout = 30

    def log_message(self, *args):
        pass

    def answer(self, code):
        self.send_response(code)
        self.send_header("Content-Length", "0")
        self.end_headers()

    def do_POST(self):
        length = self.headers.get("Content-Length") or ""
        if not re.fullmatch(r"[0-9]{1,5}", length) or int(length) > 65536:
            return self.answer(413)
        body = self.rfile.read(int(length))
        if not verify(self.headers.get("X-PS-Signature"), body):
            log("-", "refused: signature or time")
            return self.answer(401)
        try:
            r = read_request(body)
        except (ValueError, TypeError, AttributeError, RecursionError):
            log("-", "refused: request not valid")
            return self.answer(400)
        try:   # "x" fails when the file exists: this operation was taken before
            open(os.path.join(STATE_DIR, r["operation_id"] + ".taken"), "x").close()
        except FileExistsError:
            return self.answer(202)
        except OSError:
            return self.answer(500)   # not written down, so not started: PlatformSmith sends it again
        log(r["operation_id"], "accepted " + r["action"])
        try:
            self.answer(202)
        finally:
            threading.Thread(target=work, args=(r,)).start()

if __name__ == "__main__":
    os.umask(0o077)
    os.makedirs(STATE_DIR, exist_ok=True)
    ThreadingHTTPServer((os.environ["LISTEN_HOST"], int(os.environ["LISTEN_PORT"])), Receiver).serve_forever()
```

## What your scripts get

| Variable | What it holds |
|---|---|
| `NAMESPACE` | The Kubernetes namespace to deploy into. |
| `CLUSTER_NAME` | On a machine with Docker, the environment's own cluster. Empty on a cluster runner. See [below](#on-a-machine-with-docker). |
| `ENVIRONMENT_ID`, `SHORT_ID` | The environment's id, and its first 8 characters for the runtime names. |
| `OPERATION_ID` | Put it in a pod annotation, so every deploy restarts the services. |
| `NEW_ENVIRONMENT` | `true` when the environment is new and empty. Deploy only. |
| `CODE_RESTORED` | Reset only. When it is `false`, restart or redeploy the services before you finish. |
| `DNS_NAMESERVER`, `METADATA_GATE_IMAGE`, `IMAGE_PULL_SECRET` | The pod settings. Empty means: leave that part out. Deploy only. |
| `RESULT_FILE` | Where the script writes its result. |

`deploy` also gets one argument, `name=ref`, for each service the caller asked to change.

- **Exit 0 means the work is finished**, not only started. Wait for the rollout first.
- `deploy` writes every service it deployed to `RESULT_FILE`:
  `{"services": [{"name": "orders", "version": "9f3c2ab"}]}`. Each service may have a `url`. A `details`
  object with other facts for the holder is optional. Put no secret in any of them.
- On a failure, exit with another code. The script may write `{"reason": "build failed: orders"}`. The
  reason is one short plain line, and people and agents read it.
- **A reset request has no pod settings.** If the reset deploys again, let `deploy` save the three values
  for each `ENVIRONMENT_ID` and read them back.
- **Never delete the namespace.** PlatformSmith keeps its own objects there.
- The scripts' own output goes to `<operation id>.log` in `STATE_DIR`. Keep secrets out of it.

In the script, put quotes around every variable, for example `"$NAMESPACE"`.

## On a machine with Docker

There, each environment is its own small cluster, a new one included. The namespace is always
`app`. The receiver and its scripts run on the
**same machine** as the runner, with `docker` and `k3d` installed. Put this near the top of `deploy` and `reset`:

```bash
if [ -n "${CLUSTER_NAME:-}" ]; then
  KUBECONFIG="$(mktemp)"; export KUBECONFIG    # full access to this cluster: delete it at the end
  trap 'rm -f "$KUBECONFIG"' EXIT
  k3d kubeconfig get "$CLUSTER_NAME" > "$KUBECONFIG"
fi
```

- `kubectl` and `helm` then use the right cluster. If the address in the file is `host.docker.internal` and
  doesn't work, use the machine's loopback address instead.
- **Images need no registry.** After the build, load each one: `k3d image import "$image" -c "$CLUSTER_NAME"`.
  Name it by commit, not by digest, and set `imagePullPolicy: IfNotPresent`.
- `destroy` has nothing to do inside the cluster: PlatformSmith deletes it. Only remove what is outside of it.
- The receiver's user needs access to Docker, which is as strong as administrator rights. The runner on that
  machine has the same.
- The receiver still needs an `https` address that PlatformSmith can reach. On a machine without one, use a
  tunnel that the team trusts.

## Run it safely

- **HTTPS.** PlatformSmith calls only `https` addresses with a valid certificate. Put the receiver behind
  the team's load balancer or web proxy, which holds the certificate. Never open the receiver's own port
  to the internet.
- **A public address.** The host name must lead to a public address. On a self-hosted PlatformSmith, the
  operator can allow a private range.
- **Way to the cluster.** The receiver needs to reach the cluster's API, with rights only for the
  environments' app namespaces. It also needs the registry and the Git host if it builds images.
- **One instance.** Two copies with separate state folders would run the same operation twice.
- **Its own user.** Give it a user without administrator rights, except [with Docker](#on-a-machine-with-docker). Its scripts run as the same user.
- **Restarts.** Run it as a service that starts again by itself, and that stops its scripts too when it
  stops. An operation that was running is not picked up again. It fails at its deadline. Then ask for the
  deploy again, or let an admin choose **Retry reset**.
- **Clean up.** Delete files in `STATE_DIR` that are older than a day. No operation lasts that long.
- **Changing the secret.** The receiver reads the secret once, at the start. Restart it after a change.

## Try it before you register it

The secret here is a test value. Never use it for a real webhook. With `t` = `1798491600`, a body and
this secret must always give the same signature:

```text
secret     test-only-signing-secret-not-real-0001
body       {"action":"environment.reset","environment_id":"6f000000-0000-4000-8000-000000000002","namespace":"ps-env-6f0000000002-app","workspace":"0b1e7c52-3f0a-4c1e-9a10-5a1e00000001","operation_id":"0b1e7c52-3f0a-4c1e-9a10-5a1e000000a1","deadline":"2026-12-28T21:30:00Z","code_restored":true}
signature  e635abef52d178989d86a0bf43b878f5a2c0951fe00b839712b576a1b0e64804
```

Sent now, that request gets `401`, because its time is too old. That is right. To test a full run, sign a
body with the time of now and a deadline in the future.

## What else can play this role

Any system can, if it keeps the same promises: check the signature, answer within 10 seconds, run each
operation once and call back before the deadline.

- **A CI job behind a small endpoint.** The endpoint checks the signature, writes down the operation id,
  starts the job through the CI system's API and answers `202`. The job deploys and sends the signed
  callback as its last step, also when it fails. The job then needs the signing secret, from the CI
  system's own secret store. Time spent waiting for a free CI machine counts towards the deadline.
- **A cloud function with a queue.** The function checks and answers, and a worker does the deploy. Most
  functions stop too early to deploy themselves.
- **A deploy tool the team already has**, if it can check the signature over the raw body.

A CI system's own webhook address can't be used directly. It does not check this signature, and it does
not send the callback.
