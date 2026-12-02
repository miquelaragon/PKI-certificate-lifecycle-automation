# End-to-End Certificate Lifecycle Automation

> Automating ACME DNS-01 validation, certificate issuance, deployment, and runtime verification with IBM Concert and HashiCorp Vault Enterprise.

## Project status

This repository documents a working laboratory implementation. It is intentionally sanitized: credentials, tokens, private keys, internal URLs, public IP addresses, and customer-specific information are not included.

## The problem

Issuing a TLS certificate is only one part of its lifecycle. A complete renewal process may also require:

1. Creating the certificate request and private key.
2. Proving control of the requested domain.
3. Waiting for DNS propagation and CA validation.
4. Retrieving the issued certificate and chain.
5. Preparing the certificate material for the target platform.
6. Deploying it and activating it on the target service.
7. Verifying that the endpoint is actually serving the new certificate.

As certificate lifetimes become shorter, repeating these operations manually across many applications and platforms becomes difficult to scale and increases operational risk.

## Architecture

![End-to-End Certificate Lifecycle Automation architecture](diagrams/architecture.png)

The laboratory separates the certificate lifecycle into distinct responsibilities: IBM Concert orchestrates the workflow, HashiCorp Vault Enterprise manages the ACME interaction and certificate material, Let's Encrypt Staging acts as the external Certificate Authority, NS1 provides authoritative DNS for DNS-01 validation, and HAProxy represents the target TLS endpoint.

> **Note:** Let's Encrypt, NS1, and HAProxy are the components used in this laboratory. The architectural pattern is not tied to these specific implementations.

## What this demo implements

The laboratory implements the following flow:

```text
IBM Concert
    |
    | orchestrates the workflow
    v
HashiCorp Vault Enterprise (PKI External CA)
    |
    | ACME
    v
Let's Encrypt Staging
    |
    | DNS-01 challenge
    v
IBM Concert -> NS1 authoritative DNS
    |
    | TXT record published and validated
    v
Certificate issued -> Vault -> Concert -> HAProxy
    |
    v
Endpoint certificate validation
```

### Laboratory components

| Responsibility | Laboratory component |
|---|---|
| Workflow orchestration | IBM Concert |
| ACME client and certificate management | HashiCorp Vault Enterprise, PKI External CA |
| External Certificate Authority | Let's Encrypt Staging |
| Domain validation | ACME DNS-01 |
| Authoritative DNS | NS1 |
| TLS endpoint | HAProxy |
| Controlled test domain | `cse-demo.net` |

## Separation of responsibilities

- **IBM Concert** coordinates the order, challenge discovery, DNS update, polling, certificate deployment, and target service restart.
- **HashiCorp Vault Enterprise** manages the external ACME account, role policy, ACME order, private key, and issued certificate material.
- **The external CA** applies its issuance policy, validates domain control, and issues the certificate.
- **NS1** publishes the temporary DNS-01 TXT record.
- **HAProxy** consumes and serves the certificate. It is only the target selected for the lab and could be replaced by NGINX, Apache HTTP Server, F5 BIG-IP, Kubernetes Ingress, or another TLS endpoint.

## Workflow phases

1. **Request**: Concert starts a certificate order through Vault.
2. **Challenge discovery**: Vault communicates with the external CA and exposes the DNS-01 challenge.
3. **DNS fulfillment**: Concert publishes the required TXT record in NS1 and notifies Vault when external challenge fulfillment is ready.
4. **Issuance**: the CA validates the record and issues the certificate; Vault retrieves it.
5. **Deployment**: Concert prepares the PEM material, deploys it to HAProxy using Ansible, checks the deployment result, and restarts the service through SSH.
6. **Endpoint validation**: the final HTTPS endpoint is manually inspected to confirm that HAProxy is presenting the newly issued certificate.

## A record versus ACME TXT record

| Record | Example purpose | Question answered |
|---|---|---|
| `A` | `app.example.com -> 192.0.2.10` | Where is the service? |
| `TXT` | `_acme-challenge.app.example.com -> <challenge-value>` | Can the requester prove control of the domain? |

The TXT value is derived from the ACME DNS-01 challenge. It is temporary and is not a certificate, private key, or IP address.

## Why Vault if ACME already exists?

ACME standardizes communication with the CA. Vault adds centralized account and policy control, protected key and certificate handling, role-based domain restrictions, and a consistent interface for authorized workflows.

## Why Concert instead of a script?

The flow coordinates systems that respond asynchronously and can fail independently. Concert provides conditional execution, reusable polling, timeouts, deployment error handling, and visible workflow state across Vault, DNS, and the target system.

## End-to-end result

The workflow was validated using `github-demo.cse-demo.net`.

The execution created the ACME DNS-01 challenge in NS1, completed certificate issuance through Vault and Let's Encrypt Staging, deployed the resulting certificate to HAProxy, and restarted the target service.

The final endpoint was then inspected to confirm that HAProxy was presenting the newly issued staging certificate.

See the [Concert workflow documentation](docs/concert-workflow.md) for the sanitized execution evidence.

## Documentation map

- [Architecture](docs/architecture.md)
- [Concert workflow](docs/concert-workflow.md)
- [Vault configuration](docs/vault-configuration.md)
- [ACME DNS-01 flow](docs/acme-dns01-flow.md)
- [Security considerations](docs/security-considerations.md)
- [Failure handling](docs/failure-handling.md)

## External CA portability

The laboratory uses Let's Encrypt Staging. The same architectural pattern can be evaluated with another ACME-compatible CA, but interoperability must be validated against CA-specific requirements such as EAB, certificate profiles, domain authorization, key requirements, supported challenges, and renewal policies.

## Disclaimer

This is a personal educational project and not an official IBM, HashiCorp, NS1, or Let's Encrypt reference implementation. Product names are used only to describe the laboratory architecture.
