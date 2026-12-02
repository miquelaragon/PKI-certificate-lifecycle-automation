# Certificate Lifecycle Automation Architecture

![Certificate Lifecycle Automation Architecture](../diagrams/architecture-detailed.png)

This architecture separates certificate lifecycle automation into distinct responsibilities. IBM Concert orchestrates the end-to-end process, HashiCorp Vault Enterprise manages the interaction with the external Certificate Authority through ACME, NS1 provides authoritative DNS for domain validation, and HAProxy represents the TLS endpoint consuming the certificate.

## Architecture components

### IBM Concert

IBM Concert acts as the orchestration layer.

The workflow coordinates the different systems involved in the certificate lifecycle, including:

- initiating certificate requests through Vault;
- handling workflow state and conditional execution;
- coordinating DNS-01 validation;
- polling and retrying asynchronous operations;
- deploying the issued certificate to the target system;
- reloading the target service;
- verifying that the new certificate is actually being served.

Concert does not act as the Certificate Authority and does not implement ACME itself. It orchestrates the systems responsible for those functions.

### HashiCorp Vault Enterprise

HashiCorp Vault Enterprise uses the **PKI External CA** secrets engine and acts as the ACME client and certificate management layer.

The laboratory configuration contains:

- an ACME account associated with Let's Encrypt Staging;
- a Vault role controlling the permitted domain and challenge type;
- ACME orders and challenges created during certificate issuance;
- the certificate and private-key material required by the authorized workflow.

Vault provides a controlled interface between the orchestration workflow and the external Certificate Authority.

### External Certificate Authority

**Let's Encrypt Staging** is used as the external Certificate Authority in the laboratory.

The CA is responsible for:

- receiving ACME certificate orders;
- requiring proof of domain control;
- validating the DNS-01 challenge;
- applying its issuance policy;
- issuing the certificate and certificate chain.

Vault does not replace the CA. The CA remains the trusted certificate issuer.

### NS1 authoritative DNS

NS1 hosts the authoritative DNS zone used by the laboratory.

During DNS-01 validation, Concert temporarily publishes a TXT record such as:

    _acme-challenge.app.example.com
    TXT = <challenge value>

The external CA independently queries DNS and verifies that the expected value is present before allowing certificate issuance to continue.

The detailed challenge sequence is described in [ACME DNS-01 Flow](acme-dns01-flow.md).

### HAProxy

HAProxy represents the target TLS endpoint in the laboratory.

Once the certificate has been issued and retrieved through Vault, Concert performs the target-side automation required to:

1. prepare the certificate material;
2. deploy it to the target;
3. validate the HAProxy configuration;
4. reload the service safely;
5. verify that the HTTPS endpoint is presenting the new certificate.

HAProxy is not a dependency of the overall architecture. It represents a TLS-consuming platform and could be replaced by another target requiring certificate deployment.

## System interactions

The main interfaces shown in the architecture are:

| Interaction | Purpose |
|---|---|
| Concert → Vault | Certificate lifecycle operations through the Vault API |
| Vault ↔ External CA | ACME communication over HTTPS |
| Concert → NS1 | Publish the temporary DNS-01 TXT record |
| External CA → DNS | Independently validate domain control |
| Concert → HAProxy | Deploy certificate material and reload the service |
| Concert ↔ HAProxy | Verify the certificate presented by the live HTTPS endpoint |

These interfaces deliberately separate **certificate issuance**, **domain validation**, **orchestration**, and **certificate consumption**.

## Vault control model

The laboratory uses several Vault objects with different responsibilities:

### ACME account

Represents the account Vault uses when communicating with the external CA.

Laboratory example:

    letsencrypt-staging

### Role

Defines the certificate issuance policy used by the workflow.

Laboratory example:

    cse-demo

The role controls aspects such as:

- allowed domains;
- permitted subdomains;
- permitted ACME challenge types;
- CSR key parameters;
- the ACME account used for issuance.

### Order and challenge

An order represents an in-progress certificate request.

During processing, the external CA can require one or more authorization challenges. In this laboratory, domain ownership is validated using **DNS-01**.

## Sensitive material and trust boundaries

Certificate automation involves sensitive credentials and cryptographic material.

The design therefore follows an important principle:

> **Secrets and private keys must remain protected, access-controlled, and outside workflow definitions and source code.**

Examples include:

- Vault authentication credentials;
- DNS provider credentials;
- target-system credentials;
- certificate private keys.

Access should follow least-privilege principles so that each component can perform only the operations required for its role.

No operational credentials or private keys are stored in this repository.

## Replaceable laboratory components

The implementation deliberately separates architectural roles from the specific products used in the laboratory.

| Laboratory component | Architectural role | Possible alternative |
|---|---|---|
| Let's Encrypt Staging | External ACME-compatible CA | Another validated ACME-compatible CA |
| NS1 | Authoritative DNS | Corporate or cloud DNS service |
| HAProxy | TLS-consuming target | NGINX, Apache HTTP Server, F5 BIG-IP, Kubernetes Ingress, application server |

Changing one of these components may require adapting the corresponding integration, but it does not necessarily change the overall certificate lifecycle architecture.

External Certificate Authorities may also introduce additional requirements such as:

- External Account Binding (EAB);
- account or domain authorization;
- certificate profiles;
- specific cryptographic algorithms;
- challenge restrictions;
- renewal policies;
- rate limits.

For that reason, ACME compatibility should be validated against the specific CA rather than assumed solely from protocol support.

## Design principle

The key architectural idea is that certificate issuance is only one stage of the lifecycle.

A successful automation should not stop when the CA returns a certificate. The workflow should continue until the certificate has been securely deployed, the target service has activated it, and the live endpoint has been verified.

In this project:

    ACME issuance != lifecycle completion

Instead:

    Request
      → Domain validation
      → Issuance
      → Secure retrieval
      → Deployment
      → Service reload
      → Runtime verification

represents the complete success path.
