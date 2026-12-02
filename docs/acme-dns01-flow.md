# ACME DNS-01 Flow

![ACME DNS-01 validation flow](../diagrams/acme-dns01-flow.png)

This diagram shows how the DNS-01 challenge moves across the different components before the external Certificate Authority issues the certificate.

## Step-by-step flow

1. **Concert requests a certificate from Vault.**
   IBM Concert starts the workflow and sends the certificate request to the Vault PKI External CA engine.

2. **Vault creates an ACME order with the external CA.**
   Vault acts as the ACME client and creates a new certificate order with Let's Encrypt Staging.

3. **The CA returns a DNS-01 challenge.**
   Before issuing the certificate, the CA requires proof that the requester controls the requested domain. The ACME authorization therefore contains a DNS-01 challenge.

4. **Vault exposes the challenge data to Concert.**
   Vault processes the ACME challenge and exposes the DNS information required by the authorized workflow.

5. **Concert publishes the temporary TXT record in NS1.**
   Concert creates the DNS record required for the challenge in the authoritative DNS:

       _acme-challenge.app.example.com
       TXT = <challenge value>

   This TXT record is temporary. It proves control of the domain and does not contain the certificate, private key, or service IP address.

6. **The CA independently queries the authoritative DNS.**
   Once the challenge is ready for validation, the CA resolves `_acme-challenge.app.example.com` and reads the TXT record published in NS1.

7. **The CA validates domain control.**
   If the TXT value found in DNS matches the value expected for the ACME challenge, the CA considers the DNS-01 challenge successfully validated.

8. **The certificate is issued and returned through Vault.**
   After successful validation and order finalization, the CA issues the certificate. Vault retrieves the issued certificate and certificate chain so that the workflow can continue with the deployment phase.

> **Important:** NS1 does not send the challenge value directly to the Certificate Authority. NS1 only publishes the DNS record. The CA performs its own DNS lookup and verifies that the expected value is publicly available.
