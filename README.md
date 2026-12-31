# vault-demo

Ansible playbooks that show how HashiCorp Vault can control short-lived SSH certificates from Ansible Automation Platform (AAP).

This is a lab demo. It is not meant for production.

## Playbooks

| Playbook | Runs on | Purpose |
|---|---|---|
| `vault-ssh-control.yml` | `localhost` | Allows or denies new SSH certificates, with checks before and after the change |
| `minimalist-vault-ssh-control.yml` | `localhost` | Makes the same change in a single Vault task |
| `rhel-health-check.yml` | Inventory hosts | Shows basic system information from RHEL hosts |

### vault-ssh-control.yml

Sets the Vault policy `aap-ssh-demo` to allow or deny signing through the `lab` role of the `ssh-client-signer` engine.

1. Checks the survey answer, the job type and the credential.
2. Logs in to Vault once with an AppRole.
3. Reads the current policy. Stops if it is missing or has unexpected rules.
4. Updates the policy only if it differs from the selection.
5. Verifies the result in Vault.

### minimalist-vault-ssh-control.yml

Checks the same inputs, then writes the policy in one task. It does not review the existing policy first or verify it afterward. Use it to show the shortest version of the code.

### rhel-health-check.yml

Connects over SSH and displays the hostname, connected user, OS, kernel, architecture, uptime, memory, root filesystem and SELinux status. It makes no changes and does not use `become`.

Run it after allowing or denying certificates to see the effect on new SSH connections. A certificate that was already issued stays valid until it expires.

## Requirements

The two Vault playbooks need this collection, pinned in `collections/requirements.yml`:

| Collection | Version |
|---|---|
| `hashicorp.vault` | `1.4.0` |

`rhel-health-check.yml` only uses `ansible.builtin`.

To install the collection locally:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

See the [collection documentation](https://github.com/ansible-collections/hashicorp.vault) for supported Ansible and Python versions.

You also need:

- A Vault server with the SSH secrets engine mounted at `ssh-client-signer` and a signing role named `lab`
- An existing `aap-ssh-demo` policy, for `vault-ssh-control.yml`
- An AppRole that can read and update that policy
- An SSH credential for the RHEL hosts that uses certificates signed by the `lab` role

## Configuration

Set the Vault URL in both Vault playbooks to match your environment.

Both playbooks take one variable, usually from an AAP survey:

| Variable | Values |
|---|---|
| `issuance_action` | `allow` or `deny` |

They read the Vault login from environment variables. In AAP, use a custom credential type to inject them:

| Environment variable | Content |
|---|---|
| `DEMO_ROLE_ID` | AppRole role ID |
| `DEMO_SECRET_ID` | AppRole secret ID |
| `DEMO_CA_FILE` | Path to the CA certificate file for Vault |

Use the **Run** job type. Both Vault playbooks reject check mode.

## Usage

With the environment variables set:

```bash
ansible-playbook vault-ssh-control.yml -e issuance_action=deny
ansible-playbook vault-ssh-control.yml -e issuance_action=allow
ansible-playbook -i <inventory> rhel-health-check.yml
```

## Security

Do not commit role IDs, secret IDs, tokens, private keys or inventory files. Keep them in AAP credentials or another secret store.
