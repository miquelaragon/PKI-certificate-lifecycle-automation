# HashiCorp Vault Configuration

HashiCorp Vault Enterprise provides the ACME client and certificate-management layer used by this project.

Vault is **not the Certificate Authority** in this architecture. The certificate is issued by Let's Encrypt Staging. Vault sits between IBM Concert and the external CA, managing the ACME account, certificate request policy, orders, challenges, and certificate material.

The configuration used by the laboratory is:

```text
Vault Enterprise
└── PKI External CA: test-external/
    ├── ACME Account: letsencrypt-staging
    └── Role: cse-demo
        ├── Domain: cse-demo.net
        ├── Subdomains: allowed
        ├── Challenge: DNS-01
        └── CSR key: EC P-256
```

## 1. PKI External CA secrets engine

The laboratory uses the **PKI External CA** secrets engine mounted at:

```text
test-external/
```

![Vault PKI External CA secrets engine](../assets/vault-pki-external-ca.png)

*The Vault UI shows the dedicated `pki-external-ca` secrets engine used by the laboratory.*

This secrets engine allows Vault to interact with an external Certificate Authority through ACME while the external CA remains responsible for certificate issuance.

In this project:

```text
IBM Concert
    ↓
Vault PKI External CA
    ↓ ACME
Let's Encrypt Staging
```

## 2. External ACME account

Vault uses an ACME account to communicate with the external CA.

The laboratory account is:

```text
letsencrypt-staging
```

![Vault ACME account configuration](../assets/vault-acme-account.png)

*Sanitized CLI output showing the ACME account used by Vault.*

The relevant configuration is:

```text
ACME account     letsencrypt-staging
Directory        https://acme-staging-v02.api.letsencrypt.org/directory
Account key      EC P-256
```

The **directory URL** tells Vault where the external ACME service is located.

Let's Encrypt Staging is deliberately used instead of the production CA so that the workflow can be repeatedly tested without relying on production certificate issuance.

Staging certificates are not trusted by standard browser trust stores. This explains the expected browser warning shown during the final end-to-end validation.

## 3. Certificate issuance role

The ACME account determines **which CA Vault communicates with**.

The Vault role determines **what certificates the workflow is allowed to request**.

The laboratory role is:

```text
cse-demo
```

![Vault PKI External CA role](../assets/vault-pki-role.png)

*Sanitized CLI output showing the Vault role used by the workflow.*

The relevant configuration is:

```text
ACME account          letsencrypt-staging
Allowed domain        cse-demo.net
Bare domain           allowed
Subdomains            allowed
Challenge             DNS-01
CSR key               EC P-256
CSR identifier        cn_first
Vault DNS provider    none
```

This means that a request such as:

```text
github-demo.cse-demo.net
```

can be processed through the role because it belongs to the authorized `cse-demo.net` domain.

### Why is no DNS provider configured in Vault?

The role shows:

```text
dns_provider_name = ""
dns_provider_type = ""
```

This is intentional.

Vault does not modify NS1 directly in this laboratory. Instead:

```text
Vault
   ↓ exposes DNS-01 challenge
IBM Concert
   ↓ publishes TXT record
NS1
```

Once Concert has published the required DNS record, Concert notifies Vault that external challenge fulfillment is ready.

This separation allows the DNS automation to remain part of the orchestration workflow rather than coupling Vault directly to the DNS provider.

For the detailed validation sequence, see [ACME DNS-01 Flow](acme-dns01-flow.md).

## 4. Processing a certificate request

When Concert requests a certificate, it sends the requested DNS identifier through the configured Vault role.

During the portfolio execution:

```text
subdomain = github-demo
domain    = cse-demo.net
```

produced:

```text
github-demo.cse-demo.net
```

The lifecycle inside Vault can be simplified as:

```text
Concert
   ↓
Create Order
   ↓
Vault role: cse-demo
   ↓
ACME newOrder
   ↓
Let's Encrypt Staging
   ↓
DNS-01 challenge
   ↓
Vault exposes challenge
   ↓
Concert fulfills challenge through NS1
   ↓
Vault continues ACME order
   ↓
Certificate issued
```

Vault returns an `order_id`, which Concert uses to track the asynchronous certificate request.

When DNS validation is required, Concert retrieves the challenge through Vault and later marks the external challenge fulfillment as ready.

After the order completes, Concert retrieves the issued certificate material through Vault.

## 5. Certificate and private-key handling

The workflow retrieves the certificate using:

```text
certificate_format = pem_bundle
```

The returned material is then prepared for the target HAProxy deployment.

The private key is sensitive material. It must remain access-controlled and must never be committed to source control or exposed through screenshots and logs.

The resulting flow is:

```text
External CA
    ↓ certificate
Vault
    ↓ authorized retrieval
Concert
    ↓ target-specific formatting
HAProxy
```

Another target platform could require a different certificate representation, but that does not change the ACME interaction between Vault and the external CA.

## 6. How Concert interacts with Vault

The workflow uses a small set of PKI External CA operations:

| Concert action | Purpose |
|---|---|
| Create Order | Start the ACME certificate request |
| Get Order Challenge | Retrieve the DNS-01 challenge |
| Mark Challenge Fulfilled | Notify Vault that external DNS fulfillment is ready |
| Order status polling | Track asynchronous ACME processing |
| Fetch Certificate | Retrieve the issued certificate material |

The resulting separation of responsibilities is:

```text
Concert       → orchestration
Vault         → ACME client, policy and certificate management
External CA   → domain validation and certificate issuance
NS1           → authoritative DNS
HAProxy       → certificate consumer
```

## 7. Configuration summary

The working Vault configuration can be summarized as:

```text
test-external/                         PKI External CA
│
├── letsencrypt-staging                ACME Account
│   ├── Let's Encrypt Staging
│   └── Account key: EC P-256
│
└── cse-demo                           Role
    ├── Allowed domain: cse-demo.net
    ├── Bare domain: allowed
    ├── Subdomains: allowed
    ├── Challenge: DNS-01
    ├── CSR key: EC P-256
    ├── Vault-managed DNS: none
    │
    └── Order
        ├── github-demo.cse-demo.net
        ├── DNS-01 challenge
        └── issued certificate
```

The `vault/` directory contains sanitized configuration examples corresponding to this model.

A different ACME-compatible CA could replace Let's Encrypt, but interoperability should be validated against CA-specific requirements such as External Account Binding (EAB), certificate profiles, authorized domains, supported key algorithms, and renewal policies.