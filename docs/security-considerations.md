# Security Considerations

Certificate lifecycle automation handles sensitive credentials, private keys, DNS changes, and privileged operations on target systems.

The main security principle followed by this project is to keep **authentication, sensitive material, and workflow logic separated**.

## Authentication and secrets

IBM Concert uses dedicated authentication objects for the external systems involved in the workflow:

- HashiCorp Vault
- NS1
- Ansible
- SSH

Credentials are referenced by workflow actions rather than hardcoded into the workflow logic.

Operational credentials must never be committed to source control or exposed through screenshots, logs, or workflow outputs.

## Vault access

Concert should authenticate to Vault through a dedicated identity with only the permissions required by the PKI External CA operations used by the workflow.

The principle is:

> Grant access to the required certificate lifecycle operations, not general administrative access to Vault.

In this project, Vault also provides the policy boundary that restricts certificate requests through the configured role, including the permitted domain and ACME challenge type.

## Private-key handling

The private key associated with the certificate is sensitive material.

In this laboratory, the certificate material is retrieved through Vault and prepared by the workflow for deployment to HAProxy.

The laboratory deployment writes the HAProxy certificate bundle using:

```text
owner: root
group: haproxy
mode: 0640
```

## DNS access

The NS1 credentials used by Concert allow the workflow to modify authoritative DNS.

Where supported, DNS permissions should be limited to the zones and operations required for certificate validation.

The temporary DNS-01 record:

```text
_acme-challenge.<domain>
```

should be removed after successful validation.

In this laboratory, Concert performs that cleanup automatically after certificate issuance.

## Target-system access

The workflow uses:

- **Ansible** to deploy the certificate material;
- **SSH** to perform the HAProxy service operation.

These credentials should be dedicated to the automation use case and restricted to the required hosts and privileged operations.

Before adapting the workflow for production, additional controls such as configuration validation, reload, and rollback should be considered.

## Staging and production separation

This project uses **Let's Encrypt Staging**.

A production implementation should keep staging and production environments separated, including:

- ACME accounts;
- Vault roles;
- authentication objects;
- DNS credentials;
- target-system credentials;
- operational policies.

Testing certificate automation directly against production infrastructure should be avoided.

## Public repository hygiene

The assets included in this repository have been sanitized to retain the technical evidence required to understand the project without publishing operational secrets.
