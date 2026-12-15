# How koxil is built

Covers ptr match for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A CNAME cannot coexist with other records at the same name, so this case is handled explicitly.
