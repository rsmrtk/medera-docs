# ADR-0003: local only, private CA and dnsmasq

Status: accepted (2026-12-28).

## Context
The original plan was Let's Encrypt with DNS-01 in Route 53. The owner decided not to use AWS at all, not even for reads.

## Decision
- TLS: cert-manager with a private root CA. The root is trusted in the macOS login keychain; `make ca-purge` removes it. Name constraints limit the CA to `rsmrtk-camp.online`. Staging and prod share it, so the machine trusts one root.
- DNS: dnsmasq on the Mac resolves `*.rsmrtk-camp.online`, including `*.stage.rsmrtk-camp.online`, to 127.0.0.1. The Route 53 zone is not used.
- No IAM users and no AWS keys.

## Cost
- Only this Mac trusts the certificates and resolves the names. This is a simulation. In a cloud: ACME (Let's Encrypt with DNS-01 through IRSA or Pod Identity) or a managed private CA.
