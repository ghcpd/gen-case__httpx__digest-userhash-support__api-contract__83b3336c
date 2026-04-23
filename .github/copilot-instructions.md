# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/client/test_auth.py::test_digest_auth[asyncio-MD5-64-32] tests/client/test_auth.py::test_digest_auth[asyncio-MD5-SESS-64-32] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-256-64-64] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-256-SESS-64-64] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-512-64-128] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-512-SESS-64-128] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-64-40] tests/client/test_auth.py::test_digest_auth[asyncio-SHA-SESS-64-40] tests/client/test_auth.py::test_digest_auth[trio-MD5-64-32] tests/client/test_auth.py::test_digest_auth[trio-MD5-SESS-64-32] tests/client/test_auth.py::test_digest_auth[trio-SHA-256-64-64] tests/client/test_auth.py::test_digest_auth[trio-SHA-256-SESS-64-64] tests/client/test_auth.py::test_digest_auth[trio-SHA-512-64-128] tests/client/test_auth.py::test_digest_auth[trio-SHA-512-SESS-64-128] tests/client/test_auth.py::test_digest_auth[trio-SHA-64-40] tests/client/test_auth.py::test_digest_auth[trio-SHA-SESS-64-40] tests/client/test_auth.py::test_digest_auth_no_specified_qop[asyncio] tests/client/test_auth.py::test_digest_auth_no_specified_qop[trio] tests/test_auth.py::test_digest_auth_rfc_2069 tests/test_auth.py::test_digest_auth_rfc_7616_md5 tests/test_auth.py::test_digest_auth_rfc_7616_sha_256 -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
