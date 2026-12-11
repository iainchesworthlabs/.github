# Security policy

## Reporting a vulnerability

Use GitHub's private vulnerability reporting: open the repository's **Security** tab and choose
**Report a vulnerability**. Please do not open a public issue. If the tab is not available,
email support@iainchesworthlabs.com.

Include the affected version or commit, steps to reproduce, and the impact you see. You will
get an acknowledgement within a week, and an update once the report is assessed.

## Supported versions

The latest release of each project receives security fixes. Earlier releases are fixed only
when the repository's `README.md` says a `release/x.y` support branch exists.

## Verifying a release

Every release publishes `SHA512SUMS`, a detached GPG signature for each file (`*.asc`), an SPDX
SBOM (`sbom.spdx.json`), and a build-provenance attestation.

```bash
# 1. Import the project key (committed as docs/signing-key.asc) and check its fingerprint:
gpg --import signing-key.asc
gpg --fingerprint            # must match: FD13 CB8C AC83 1664 8CD9  74D0 8149 254C 4189 4DBE

# 2. Verify the checksum file and the files:
gpg --verify SHA512SUMS.asc SHA512SUMS
sha512sum --check SHA512SUMS

# 3. Verify the provenance attestation:
gh attestation verify <file> --repo iainchesworthlabs/<repository>
```

Builds named `*-testsigned` are for testing and are signed with a personal certificate authority
that no other machine trusts. Builds named `*-unsigned` carry no platform signature. The GPG
signatures and checksums above cover both.
