# Security policy

## Reporting

Report vulnerabilities privately through GitHub: open the repository's Security tab and choose
"Report a vulnerability" (private vulnerability reporting). Do not open a public issue or pull
request for a security problem.

## Leaked signing keys

If a publisher's private signing key has leaked or may have leaked, report it the same way and
name the publisher id and the `key_id`. Also open a revocation pull request as described in
[CONTRIBUTING.md](CONTRIBUTING.md); the report lets the owner act before that PR is reviewed.
A revoked key is final: Sylvode servers that follow the index disable its packages.

## Scope

This repository holds index metadata and images only. A vulnerability in a listed package belongs
to that package's publisher; report it to them, and tell the owner here if the version should be
yanked or revoked in the index. Vulnerabilities in Sylvode itself go to the Sylvode repository's
private reporting channel.
