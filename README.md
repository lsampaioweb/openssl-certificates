# Verify, Create, and Import Certificates

This set of playbooks can verify if the certificate created by our own Certificate Authority (CA) is still valid, create new certificates if necessary, and import certificates into multiple applications.

## Requirements

- The Ansible server must be running a Linux-based OS (tested on Oracle Linux and Ubuntu).

## Extra Variables from a file

You can also provide extra variables using a YAML file. For example, to create a file named `extra-vars.yml` with the following content:

```yaml
domain_context: "home"
execution_environment: "prd"
certificates: ["pve", "grafana", "zabbix"]
```

The default certificate search path is `/opt/certificates/<year>/<domain>/<environment>`, where the year comes from the CA host's facts. Each certificate has a directory beneath this path. A `path` extra variable overrides the search path. The controller preparation role can link `/opt/certificates` to this repository's `certificates` directory.

Certificate settings are merged recursively in this order: [shared defaults](vars/config.yml), `vars/config-<domain_context>.yml`, the certificate directory's `config.yml`, and `extra_config_vars`. Import settings use the corresponding `vars/import*.yml`, certificate `import.yml`, and `extra_import_vars`. The playbooks can rewrite certificate-specific configuration files and back up previous versions.

## Exclude Folders

To exclude specific folders from execution, prepend an **underscore** ("_") to the folder name.

- These folders will be processed:

  `pve`, `grafana`, `zabbix`

- These folders will be excluded:

  `_backup`, `_old`

## Config Variables

1. Signing method (`certificate.signing_provider`):

    Specifies the method used to sign the certificate.

    Options:
    - `openssl`: Sign the certificate using the OpenSSL provider (**default**).
      - `selfsigned`: Creates a self-signed certificate, meaning the certificate will be signed by the entity that created it (not by an external or trusted CA)..
      - `ownca`: Uses a custom Certificate Authority (CA) defined within the playbook or role.
    - `vault`: Vault PKI signing is not implemented.

    Select `selfsigned` or `ownca` with `certificate.provider`.

  1. PKCS#12 encryption (`pkcs12.encryption`):

    Specifies the encryption method used for PKCS#12 files.

    Options:
    - `auto`: Use the cryptography backend's default encryption (**default**).
    - `compatibility2022`: For Windows servers prior to Windows Server 2022.

## Supported Import Types

1. [Debian/Ubuntu](roles/import/tasks/linux/debian_ca.yml)
1. [macOS Keychain](roles/import/tasks/macos/keychain.yml)

## How to Execute

1. Install the required roles and collections on the `Ansible Controller` server:

    - Choose the inventory file, the default is `inventory/hosts`:
      ```bash
      ansible-playbook prepare_controller.yml -i inventory/hosts -K
      ```

    - Specify the server name in the `--limit` parameter to prepare only that host, or omit it to prepare all hosts in the inventory:
      ```bash
      ansible-playbook prepare_controller.yml --limit "server-name" -K
      ```

    - To run the playbook with specific tags, use the `--tags` option. For example, to run only untagged tasks and dev_environment tasks:
      ```bash
      ansible-playbook prepare_controller.yml --tags "untagged,dev_environment" -K
      ```

1. Configure secret providers before issuing certificates:

  The shared default is `vault`, but the current Vault secret read and write tasks are placeholders. Select an implemented provider, such as `keyring` or `keychain`, in the certificate configuration. For OpenSSL `ownca` signing, `private_key.secret_provider` must also provide the signing CA key's passphrase. Configure `pkcs12.secret_provider` and `notification_mail.smtp_secret_provider` independently.

1. Save the SMTP password in the secret manager:

    The playbook can send an email notification after creating a certificate. Store the SMTP password in the configured secret provider on the CA host; never hardcode credentials in source files. The following example applies when `notification_mail.smtp_secret_provider` is `keyring` and an unlocked Linux Secret Service is available.

    The secret key `certificate_smtp_password` matches the default value of `config_vars.notification_mail.smtp_password_id` in `vars/config.yml`. Override that variable if you use a different key name.

    - Store the password:
      ```bash
      secret-tool store --label="certificate_smtp_password" password "certificate_smtp_password"
      ```

    - Confirm an entry is available without printing its value:
      ```bash
      secret-tool lookup password "certificate_smtp_password" >/dev/null
      ```

1. Set up the Ansible user on each target host (required for certificate import):

    **Note**: This local user approach is a temporary solution until an LDAP/AD-based user is available. When that time comes, only `ANSIBLE_USER` and `ANSIBLE_PASSWORD` env vars need to be updated — no playbook changes required.

    The import playbook connects to target hosts using a dedicated local user. Run these commands **on each target host**:

    - Create the user:
      ```bash
      sudo useradd -m -s /bin/bash usr_ansible
      ```

    - Set a strong password:
      ```bash
      sudo passwd usr_ansible
      ```

    - Grant passwordless sudo:
      ```bash
      sudo visudo -f /etc/sudoers.d/usr_ansible
      ```
      Add this single line — `visudo` validates syntax before writing, so it won't corrupt sudoers:
      ```
      usr_ansible ALL=(ALL) NOPASSWD: ALL
      ```

    Then, back **on the Ansible controller**, store the password in the secret manager and set the environment variables:

    - Store the password:
      ```bash
      secret-tool store --label="usr_ansible" password "usr_ansible"
      ```

    - Add the connection env vars to your shell profile:
      ```bash
      echo 'export ANSIBLE_USER="usr_ansible"' >> ~/.bashrc
      echo 'export ANSIBLE_PASSWORD="$(secret-tool lookup password usr_ansible)"' >> ~/.bashrc
      source ~/.bashrc
      ```

    - Test the connection before running the playbook:
      ```bash
      ssh usr_ansible@target-host
      ```

1. Generate all components of a certificate:

    1. Configuration File:

        Each certificate can have its own configuration file. If no specific config file is provided, the playbook will use the default [config file](vars/config.yml).

    1. Generate individual components of a certificate:

        - Create the private key:
          ```bash
          ansible-playbook create_private_key.yml -e @extra-vars.yml
          ```

        - Create the Certificate Signing Request (CSR):
          ```bash
          ansible-playbook create_csr.yml -e @extra-vars.yml
          ```

        - Create the certificate:
          ```bash
          ansible-playbook create_certificate.yml -e @extra-vars.yml
          ```

        - Create the PKCS#12 file:
          ```bash
          ansible-playbook create_pkcs12.yml -e @extra-vars.yml
          ```

    1. Generate all components of a certificate in one step:

        - Create all files using OpenSSL:
          ```bash
          ansible-playbook create_all.yml -e @extra-vars.yml
          ```

1. Verify a certificate:

    ```bash
    ansible-playbook verify_certificate.yml -e @extra-vars.yml
    ```

    This playbook selects expiring entries from the certificate database, not the `certificates` list in `extra-vars.yml`. It can send notifications and archive and remove an expired certificate directory after backup. It is not a read-only certificate-chain verification.

  1. Update certificate metadata for directories selected through `extra-vars.yml`:

    ```bash
    ansible-playbook update_metadata.yml -e @extra-vars.yml
    ```

  1. Process database entries selected for renewal:

    ```bash
    ansible-playbook pipeline.yml -e @extra-vars.yml
    ```

    The pipeline attempts to back up and regenerate certificates and import them during configured maintenance windows. Review the current pipeline and database tasks before relying on per-certificate renewal overrides or progress recovery.

1. Import existing certificates:

    ```bash
    ansible-playbook import_certificate.yml -e @extra-vars.yml
    ```

## Check the Created Files

1. Check a Private Key

    Use an explicit filename. OpenSSL prompts for the passphrase when the key is encrypted. `-noout` prevents printing the private key.

    ```bash
    openssl pkey -in certificate.key -check -noout
    ```

1. Check a Certificate Signing Request (CSR)

    ```bash
    openssl req -text -noout -verify -in certificate.csr
    ```

1. Check a Certificate

    ```bash
    openssl x509 -text -noout -in certificate.crt
    ```

1. Check a PKCS#12 File (.pfx or .p12)

    ```bash
    openssl pkcs12 -info -noout -in certificate.pfx
    ```

    OpenSSL prompts for the PKCS#12 passphrase. Replace the example filenames with the actual certificate filenames.

**Created by:**

1. Luciano Sampaio
