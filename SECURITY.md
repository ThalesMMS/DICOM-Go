# Security policy

## Reporting a vulnerability

Use [GitHub's private vulnerability reporting form](https://github.com/ThalesMMS/DICOM-Go/security/advisories/new)
to contact the maintainers. Keep vulnerability details out of public issues
and pull requests while the report is under review.

Include the affected package or command, the version or commit, the Go
version, the operating system and any build tags or optional codecs. Describe
the impact, how to reproduce the problem and what you expected to happen.
Mention whether you can reproduce it on the latest `main` if you have checked.

Use synthetic DICOM files and test credentials. Patient information can
appear in private tags, filenames, logs, overlays and burned-in pixel data.
Do not attach patient data, credentials, private keys or production traffic.

## Deployment

Run the example DICOM network services on trusted networks. Applications
are responsible for transport security, authentication, authorization,
credential storage and audit retention.
