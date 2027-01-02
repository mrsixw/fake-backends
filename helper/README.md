# fake-backends-testing

pytest fixtures that start a fake GitHub, JIRA or Jenkins, reset it before every test, and drive it: give it data, make it fail, and see what it was sent. It needs Python 3.11 or later.

The fakes are container images, published by [fake-backends](https://github.com/mrsixw/fake-backends), which documents [GitHub](https://github.com/mrsixw/fake-backends/blob/main/docs/github.md), [JIRA](https://github.com/mrsixw/fake-backends/blob/main/docs/jira.md) and [Jenkins](https://github.com/mrsixw/fake-backends/blob/main/docs/jenkins.md), and the [faults](https://github.com/mrsixw/fake-backends#fault-rules) they can be given.

## Install

Pin it as a test dependency, at the same version as the images. Each [release](https://github.com/mrsixw/fake-backends/releases) lists the digests to use:

```toml
[dependency-groups]
e2e = [
    "fake-backends-testing==0.3.2",
]
```

pytest loads the plugin automatically once it is installed.

## Use

Declare each fake in `conftest.py`. The name you assign is the fixture's name:

```python
from fake_backends.testing import fake_fixture

fake_github = fake_fixture(
    "github",
    image="ghcr.io/mrsixw/fake-github:0.3.2@sha256:...",
    seed={"tokens": {"token-alice": "alice"}},
)
```

```python
def test_rate_limited(fake_github, run_cli):
    fake_github.add_fault({
        "match": {"path": "/user"},
        "action": {"type": "respond", "status": 403,
                   "headers": {"X-RateLimit-Remaining": "0"}},
    })
    result = run_cli("--github-url", fake_github.url())
    assert [r["path"] for r in fake_github.requests()] == ["/user"]
```

- **Lifetime:** each fake starts once per session and is reset before every test, then reseeded if `seed` was given, or loaded with one of its ready-made seeds if `fixture` was (for example `fixture="breakfast-fixtures"`). At the end of the session it is stopped and removed. If any test failed, its logs are printed first.
- **Configuring a fake:** `env=` sets its environment, for example `fake_fixture("jira", ..., env={"FAKE_JIRA_MODE": "server"})`.
- **The client** (`FakeClient`) has `seed()`, `load_fixture()`, `fixtures()`, `reset()`, `add_fault()`, `faults()`, `remove_fault()`, `clear_faults()`, `requests()`, `healthy()` and `url()`. A refused call raises `FakeControlError` with the fake's reason.
- **Without pytest:** `start_fake(backend, image=...)` returns a `RunningFake` with a `client`, `logs()` and `stop()`.

## Container runtimes

Container mode, the default, uses docker if it answers, otherwise Apple's `container`. Docker comes first so that local runs match CI. A runtime that is installed but not running gives a `RuntimeUnavailable` naming the fix (`is Docker running?`, `run container system start`), rather than a timeout. On Macs where Apple's published ports don't forward, the helper reaches the container on its own address instead.

## Process mode

To work on a fake and a consumer side by side, run the server from a fake-backends checkout instead of an image:

```bash
FAKE_BACKENDS_MODE=process FAKE_BACKENDS_SOURCE=~/git_repos/fake-backends make e2e
```

This needs `uv`. The fixture runs `uv run python -m fake_backends.server` from that checkout.
