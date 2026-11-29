# Security policy

This is an independent community project, maintained on a best-effort basis.
There is no commercial support and no guaranteed response time.

ceph-aio is a single-container Ceph cluster for development and testing. It is
not hardened for production use, and its defaults (a fixed dashboard password,
test RGW keys) assume a trusted local environment.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's private vulnerability
reporting: open the **Security** tab and choose **Report a vulnerability**, or
go to <https://github.com/benemon/ceph-aio/security/advisories/new>.

Do not open a public issue for a suspected vulnerability.

Include enough detail to reproduce the problem: the image tag, how the
container was started, and the impact you observed. A proof of concept helps
but is not required.

Vulnerabilities in Ceph itself or in the `quay.io/ceph/ceph` base image belong
upstream with the Ceph project; rebuilt images pick up their fixes through the
weekly build.

## Supported versions

Fixes land on `main` and ship in the next weekly image build. Only the rolling
major-version tags (for example `v19`) are supported; dated tags are immutable
snapshots that expire after four weeks.
