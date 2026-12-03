# IBM Concert Workflow

IBM Concert orchestrates the complete certificate lifecycle across HashiCorp Vault Enterprise, Let's Encrypt Staging, NS1 authoritative DNS, and the target HAProxy server.

The workflow does not implement ACME itself. HashiCorp Vault acts as the ACME client through the PKI External CA secrets engine. Concert coordinates the operations performed before, during, and after certificate issuance.

## Workflow responsibilities

The workflow performs the following high-level phases:

1. Compose the requested certificate name.
2. Create an ACME order through Vault.
3. Wait for the order to require challenge fulfillment.
4. Retrieve the DNS-01 challenge.
5. Create the required DNS records in NS1.
6. Notify Vault that the challenge has been fulfilled.
7. Wait for certificate issuance.
8. Remove the temporary DNS-01 TXT record.
9. Retrieve the issued certificate and private key from Vault.
10. Prepare the certificate bundle expected by HAProxy.
11. Deploy the certificate using Ansible.
12. Stop the workflow if deployment fails.
13. Restart HAProxy through SSH after a successful deployment.

## Authentication and integrations

The workflow integrates with Vault, NS1, Ansible, and the target system through dedicated authentication objects, keeping access credentials separate from the workflow control logic.

![Sanitized authentication objects used by the workflow](../assets/concert-authentications.png)

*Sanitized representation of the authentication objects used by the workflow. Names and references have been replaced for public documentation.*

### Vault authentication

Concert references a HashiCorp Vault authentication object when invoking the PKI External CA actions.

The Vault integration is used to:

- create the ACME order;
- retrieve the order challenge;
- mark the challenge as fulfilled;
- poll the order state;
- retrieve the issued certificate and private key.

The actual Vault token is not embedded in the workflow definition or stored in this repository.

### NS1 authentication

Concert uses a separate NS1 authentication object to manage DNS records.

In this laboratory, the NS1 integration performs three operations:

1. Create the service A record when required by the laboratory.
2. Create the temporary DNS-01 TXT record.
3. Delete the TXT record after successful certificate issuance.

The NS1 API key is managed by the platform authentication object and is not included in the public project.

### Target-system authentication

Two mechanisms are used for the target HAProxy system:

- **Ansible authentication** deploys the certificate bundle.
- **SSH authentication** restarts the HAProxy service.

> **Security principle:** Credentials are stored and managed separately from the workflow logic and accessed only through the authentication references required by each action.

## Workflow variables

The workflow is parameterized so that authentication, Vault configuration, ACME challenge selection, issuance policy, and domain information can be managed independently from the workflow control logic.

![Sanitized workflow input variables](../assets/concert-workflow-variables.png)

*Sanitized view of representative workflow input variables.*

The real laboratory domain, `cse-demo.net`, is intentionally retained because it is used later in the end-to-end execution evidence.

### Input variables

| Variable | Type | Required | Purpose | Public example |
|---|---|---:|---|---|
| `vault_credentials` | Authentication | Yes | Authentication reference used for Vault operations | `<VAULT_AUTH_REFERENCE>` |
| `cert_engine` | String | No | Vault PKI External CA mount path | `pki-external-ca` |
| `challenge_type` | Enum | No | ACME challenge requested from Vault | `dns-01` |
| `role` | String | Yes | Vault PKI External CA role | `certificate-demo` |
| `domain` | String | No | Base DNS zone used for the request | `cse-demo.net` |
| `subdomain` | String | No | Hostname or wildcard label | `github-demo` |
| `cert_host` | Authentication | Yes | SSH authentication reference for the TLS target | `<TARGET_SSH_AUTH_REFERENCE>` |
| `cert_host_path` | String | Yes | Target path used for certificate deployment | `<TARGET_CERTIFICATE_PATH>` |

The `challenge_type` variable permits:

```text
dns-01
http-01
tls-alpn-01
```

The implemented branch in this laboratory is **DNS-01**. The presence of the other enum values does not by itself mean that the complete HTTP-01 or TLS-ALPN-01 orchestration paths have been implemented.

### Runtime variables

| Variable | Purpose |
|---|---|
| `common_name` | Fully qualified domain name constructed from `subdomain + "." + domain` |
| `order_id` | Identifier returned by Vault for the ACME order |
| `order_status` | Tracks the current processing state of the order |

The workflow composes the requested name dynamically:

```text
common_name = subdomain + "." + domain
```

For example:

```text
subdomain = github-demo
domain = cse-demo.net

common_name = github-demo.cse-demo.net
```

## Workflow phases

### Phase 1: Compose the certificate name

The `Compose_common_name` assignment creates the requested FQDN from the workflow inputs.

```text
$common_name = $subdomain + "." + $domain
```

Keeping the domain and subdomain separate makes the workflow easier to reuse for different hosts within an authorized DNS zone.

### Phase 2: Create the ACME order

The `Create_order` action calls the Vault PKI External CA engine using:

- the Vault authentication reference;
- the PKI External CA mount;
- the configured Vault role;
- the requested DNS identifier.

Conceptually, the request contains:

```json
{
  "identifiers": [
    "github-demo.cse-demo.net"
  ]
}
```

Vault returns an `order_id`, which the workflow stores for all subsequent operations.

![ACME order creation in IBM Concert](../assets/concert-workflow-order.png)

*The workflow composes the requested FQDN, creates the ACME order through Vault, stores the resulting order ID, and waits for the order to reach the state required for challenge processing.*


### Phase 3: Wait for the order state

The workflow invokes a reusable subworkflow to poll the Vault order until it reaches:

```text
awaiting-challenge-fulfillment
```

This is important because ACME processing is asynchronous. The workflow must not assume that the challenge is immediately available after order creation.

The subworkflow encapsulates order polling rather than duplicating the waiting logic throughout the main workflow.

### Phase 4: Evaluate whether a challenge is required

The workflow evaluates the order state.

If the order requires challenge fulfillment, the DNS-01 branch continues. Otherwise, the workflow records:

```text
Challenge not required
```

and continues to certificate retrieval.

### Phase 5: Handle wildcard identifiers

If the requested subdomain is:

```text
*
```

the workflow temporarily changes the identifier used to retrieve and fulfill the challenge.

This accommodates the relationship between a wildcard request and the base-domain authorization used during DNS-01 processing.

After issuance, the workflow reconstructs the original wildcard common name for the deployment phase.

### Phase 6: Retrieve the DNS-01 challenge

The `Get_challenge` action retrieves the ACME challenge from Vault using:

- the Vault role;
- the order ID;
- the certificate identifier;
- `dns-01` as the challenge type.

Vault exposes the challenge authorization value required for the DNS TXT record.

Conceptually, the workflow receives:

```text
_acme-challenge.app.example.com
TXT = <challenge value>
```

The challenge value is not the certificate or private key. It is temporary proof that the requester controls the DNS namespace.

See [ACME DNS-01 Flow](acme-dns01-flow.md) for the protocol-level explanation.

![DNS-01 challenge processing in IBM Concert](../assets/concert-workflow-dns01-part1.png)

*The DNS-01 branch handles conditional challenge processing, wildcard-specific logic, challenge retrieval through Vault, and the beginning of the DNS operations.*


### Phase 7: Create DNS records in NS1

The workflow performs two separate DNS operations.

#### Service A record

The laboratory creates an A record that maps the requested service name to the target IPv4 address:

```text
github-demo.cse-demo.net
A = <TARGET_IPV4_ADDRESS>
```

This record answers:

> Where is the target service?

The address used in the actual laboratory has been removed from this documentation.

#### ACME TXT record

The workflow creates the temporary DNS-01 record:

```text
_acme-challenge.github-demo.cse-demo.net
TXT = <challenge value>
```

This record answers:

> Can the certificate requester prove control of the domain?

The A and TXT records therefore serve different purposes. The A record directs application traffic, while the TXT record temporarily proves domain control to the Certificate Authority.

### DNS-01 evidence in authoritative DNS

![DNS-01 records created in NS1](../assets/ns1-acme-challenge.png)

The screenshot shows the two records created during the real laboratory execution:

- `github-demo.cse-demo.net` — service **A record**
- `_acme-challenge.github-demo.cse-demo.net` — temporary ACME DNS-01 **TXT record**

The Certificate Authority does not receive the TXT value directly from NS1. Instead, it performs an independent DNS lookup and verifies that the expected value is present.

The challenge value shown in the screenshot has been partially redacted for public documentation.

For the protocol-level explanation, see [ACME DNS-01 Flow](acme-dns01-flow.md).

### Phase 8: Notify Vault that the challenge is ready

After publishing the TXT record, Concert invokes the Vault `Mark Challenge Fulfilled` action.

This informs Vault that the external fulfillment operation has been completed and that ACME validation can continue.

### Phase 9: Wait for certificate issuance

The workflow invokes the order-status subworkflow again and waits for:

```text
completed
```

The configured timeout for this stage is 60 seconds in the current laboratory workflow.

This phase waits while the external ACME process completes operations such as:

- CA validation of the DNS-01 challenge;
- ACME order finalization;
- certificate issuance;
- retrieval of the final certificate state through Vault.

### Phase 10: Remove the temporary challenge record

After the order reaches the completed state, Concert deletes:

```text
_acme-challenge.app.example.com
```

from NS1.

The TXT record is no longer required after DNS-01 validation has completed.

The service A record remains because clients still need it to resolve the TLS endpoint.

![Completion of the DNS-01 branch](../assets/concert-workflow-dns01-part2.png)

*Concert notifies Vault that external challenge fulfillment is ready, waits for certificate issuance, and removes the temporary DNS-01 TXT record after the order completes.*


### Phase 11: Retrieve the certificate

The `Fetch_cert` action retrieves the certificate from Vault using:

```text
certificate_format = pem_bundle
```

The response contains the issued certificate material and the corresponding private key managed through the configured Vault issuance workflow.

Access to this response must be restricted because the private key is sensitive material.

### Phase 12: Prepare the HAProxy bundle

HAProxy expects the certificate chain and corresponding private key in an appropriate PEM representation.

The workflow:

1. combines the certificate and private key;
2. adjusts newline formatting;
3. prepares the content for deployment to the configured target path.

This transformation belongs to the target-specific deployment phase. Another target platform could require a different representation, such as separate PEM files, PKCS#12, JKS, or a Kubernetes TLS Secret.

### Phase 13: Deploy using Ansible

The `upload_cert` action runs an Ansible playbook against the target host.

The playbook:

- uses privilege escalation;
- writes the prepared certificate content to the target path;
- sets the owner to `root`;
- sets the group to `haproxy`;
- applies file mode `0640`.

Conceptually:

```yaml
owner: root
group: haproxy
mode: "0640"
```

The target inventory name, authentication reference, and infrastructure-specific paths are not included in the public repository.

### Phase 14: Enforce deployment failure handling

After the Ansible action, the workflow evaluates:

```text
upload_cert.success
```

If the upload failed, the workflow throws an error and prevents the process from continuing as if deployment had succeeded.

This is an important distinction between orchestration and a simple sequence of commands: execution state is explicitly evaluated and failure becomes part of the workflow control flow.

### Phase 15: Restart HAProxy

After successful deployment, Concert connects to the target through SSH and runs the service operation required by the laboratory:

```text
sudo systemctl restart haproxy
```

The current implementation performs a **restart**, not a reload.

In a production-oriented version, an additional validation step should run before restart, for example:

```text
haproxy -c -f /etc/haproxy/haproxy.cfg
```

Depending on the target platform and operational requirements, a reload may also be preferable to a full restart.

### Deployment implementation

![Certificate deployment workflow in IBM Concert](../assets/concert-workflow-deployment.png)

*The deployment section prepares the certificate material, uses Ansible to place it on the target system, evaluates the deployment result, and only then continues to the SSH operation used to restart HAProxy.*

### Successful workflow completion

![Successful IBM Concert workflow execution](../assets/concert-workflow-success.png)

*A successful execution reaches the final workflow state after certificate issuance, certificate retrieval, deployment to the target system, and the HAProxy service operation.*

The ACME order identifier from the original execution has been partially redacted in the public screenshot.

## Implemented control-flow features

The workflow contains several orchestration mechanisms:

- parameterized inputs;
- authentication references;
- reusable order-status polling;
- conditional challenge processing;
- wildcard-specific handling;
- asynchronous waiting;
- DNS creation and cleanup;
- target-specific certificate formatting;
- explicit deployment error handling;
- separate Ansible and SSH actions.

This makes the workflow more than a sequence of API calls. It coordinates independent systems that have different states, response times, and failure modes.

## Current implementation boundaries

The following capabilities are implemented:

- ACME order creation through Vault;
- DNS-01 challenge retrieval;
- A and TXT record creation in NS1;
- challenge fulfillment notification;
- asynchronous order polling;
- certificate retrieval;
- DNS TXT cleanup;
- HAProxy bundle preparation;
- Ansible deployment;
- deployment failure handling;
- HAProxy restart.

The following capabilities are not currently implemented as active workflow steps and represent natural production-oriented improvements:

- explicit DNS propagation verification before notifying Vault that challenge fulfillment is ready;
- HAProxy configuration validation before restarting the service;
- HAProxy reload instead of a full restart where operationally appropriate;
- automated runtime inspection of the certificate served by the HTTPS endpoint;
- rollback to the previous certificate if deployment or activation fails;
- implemented orchestration branches for HTTP-01 and TLS-ALPN-01.

## End-to-end validation

The final validation is performed against the TLS endpoint itself.

![TLS certificate validation on the final endpoint](../assets/endpoint-certificate-validation.png)

The certificate viewer confirms that HAProxy is presenting a certificate for:

    github-demo.cse-demo.net

The certificate shown in the final endpoint was issued by the **Let's Encrypt Staging** infrastructure during the demonstrated workflow execution.

### Why does the browser show "Not secure"?

The laboratory deliberately uses **Let's Encrypt Staging**.

Staging certificates are intended for testing and are not trusted by standard browser trust stores. The browser warning is therefore expected and does not indicate that the certificate deployment failed.

The relevant validation points are:

- the certificate is presented by the final TLS endpoint;
- the certificate Common Name matches `github-demo.cse-demo.net`;
- the issuer belongs to Let's Encrypt Staging;
- the certificate has the newly issued validity period;
- the certificate is being served after the Concert deployment workflow completes.

This validates the complete lifecycle demonstrated by the project:

    IBM Concert
        → HashiCorp Vault Enterprise
        → ACME
        → Let's Encrypt Staging
        → DNS-01 / NS1
        → Certificate issuance
        → Vault
        → Concert
        → HAProxy
        → Live TLS endpoint
