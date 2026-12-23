# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

Report it privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability** (<https://github.com/includeamin/openapi-aggregator/security/advisories/new>).

Include what you found, how to reproduce it (a config and the specs involved, if they matter), and
the version (`openapi-aggregator --version`). You will get a reply as soon as the report is read;
this is a small project, so please allow a few days.

## What is in scope

The CLI, the library crates, the GitHub Action and its installer, the Docker image, and the
browser playground. Things this project cares about in particular:

- reading files outside the config directory through external `$ref`s (the CLI sandboxes these);
- fetching sources over HTTP, including headers and tokens set in the config;
- the installer's download and checksum verification.

## Supported versions

Only the latest release receives fixes. Releases are published often and are not backported.
