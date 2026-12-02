# Failure Handling

This project is a working laboratory implementation rather than a production-ready certificate management platform.

While building the workflow, a few failure scenarios became particularly relevant because the process depends on several external systems: Vault, the Certificate Authority, DNS, and the target server.

## What the workflow already handles

### ACME operations are asynchronous

Creating an ACME order does not mean that the certificate is immediately available.

The workflow therefore polls the order through Vault and waits for the expected states before continuing:

```text
Create order
     ↓
Wait for challenge
     ↓
Fulfill challenge
     ↓
Wait for certificate
```

A timeout is also used while waiting for certificate issuance.

### Deployment errors

After Ansible uploads the certificate to the target server, Concert checks whether the operation succeeded.

If the upload fails, the workflow throws an error instead of continuing with the HAProxy restart.

```text
Upload certificate
       ↓
Successful?
   ┌───┴───┐
   No      Yes
   ↓        ↓
 Error    Restart HAProxy
```

### DNS cleanup

The DNS-01 TXT record is temporary.

After successful certificate issuance, Concert removes:

```text
_acme-challenge.<domain>
```

from NS1.

## What I would improve for production

The demo focuses on proving the end-to-end flow, so there are additional controls I would add before using the same pattern in production.

### Verify DNS propagation

Before notifying Vault that the DNS-01 challenge is ready, the workflow should verify that the expected TXT value is actually visible in DNS, for example with a polling subworkflow.

### Validate HAProxy before restart

Before restarting HAProxy, the workflow should validate its configuration, for example:

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
```

This would prevent an invalid configuration from affecting the running service.

### Verify the certificate automatically

In the demo, the final certificate is verified manually against the HTTPS endpoint.

A production version should automate that verification and confirm that the service is presenting the newly issued certificate.
