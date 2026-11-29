---
name: certificate-lifecycle
description: "Use when creating or changing certificates, certificate authorities, SANs, key or signing settings, trust-store imports, certificate metadata, expiry alerts, or renewal pipelines in this Ansible project."
---

# Certificate Lifecycle

## Identify the request

1. Determine whether the request concerns a certificate definition, shared defaults, issuance, import, metadata, notification, or renewal.
2. Resolve the certificate name, domain context, CA environment, year, and target directory from the request and current configuration. Ask about any values that remain ambiguous and would change the result.
	A `stg` hostname identifies a staging service, not a separate staging CA. This project uses its `prd` CA environment for both staging and production services unless the user specifies otherwise.
3. For a new certificate, determine its CN, DNS and IP SANs, issuer, intended use, and any target-specific requirements. Use existing defaults only where appropriate; do not invent hostnames or IP addresses.
4. Distinguish editing definitions from issuing certificates or changing live systems. Do not imply that changing a configuration file has issued or deployed a certificate.

## Locate the owning files

- Start with `group_vars/all.yml`, `extra-vars.yml`, `vars/context.yml`, and the selected `vars/context-<domain_context>.yml` to determine selection and runtime paths.
- Inspect `roles/pki/tasks/main.yml`, `find_certificates_in_folder.yml`, and `iterate_over_list_of_certificates.yml` for discovery, exclusions, path parsing, and certificate naming. A supplied `path` overrides the constructed search path. The default constructed path uses the CA host's gathered year, domain, and environment.
- For an individual certificate, inspect its directory under `certificates/<year>/<domain>/<environment>/<name>/` and the nearest comparable certificate. Change its `config.yml` for certificate-specific settings and its `import.yml` only when an import is requested.
- For shared settings, inspect `vars/config.yml` and the selected `vars/config-<domain_context>.yml`; for shared import settings, inspect `vars/import.yml` and `vars/import-<domain_context>.yml`. Avoid changing shared defaults for a one-certificate request.
- Trace configuration changes through `roles/pki/tasks/load_config_files.yml`; trace import changes through `roles/import/tasks/load_import_files.yml`. Both merge base, domain, certificate, then extra-variable overrides, and both can rewrite certificate-specific files.
- For issuance behavior, inspect the relevant `roles/private_key/`, `roles/csr/`, `roles/certificate/`, or `roles/pkcs12/` tasks. For provider-specific behavior, verify the dispatched task is implemented before proposing a configuration-only change.
- For import behavior, inspect `roles/import/tasks/main.yml` and the relevant provider task. Existing legacy or backup examples do not establish that a provider is active.
- For expiry, renewal, notification, or backup changes, trace `roles/verify/`, `roles/pipeline/`, `roles/db/`, `roles/notify/`, and `roles/backup/` as relevant. Check database fields and their producers as well as consumers.
- For playbook sequencing, inspect `site.yml`, the individual `create_*.yml` playbooks, `import_certificate.yml`, `update_metadata.yml`, `verify_certificate.yml`, and `pipeline.yml` as relevant. Do not assume verification and renewal scan the same inputs.

## Check behavior before editing

1. Read the current implementation and applicable Ansible instruction files for every file being changed. Treat this map as a starting point, not a substitute for checking current code.
2. Check how the selected certificate inherits defaults and whether a nearby versioned example matches the current schema.
3. Resolve the effective private-key, PKCS#12, and SMTP secret providers after all configuration overrides. Check that the selected provider tasks are implemented and that required secret storage is available without exposing secret values. Vault secret storage and Vault PKI signing are separate capabilities.
4. For OpenSSL `ownca` signing, check the issuer configuration and secret location: `roles/certificate/tasks/openssl.yml` reads the CA key passphrase using the leaf certificate's `private_key.secret_provider`, not the issuer's configuration.
5. Determine whether the target needs an unencrypted private key before setting `private_key.passphrase` to an empty string. An empty value disables private-key encryption and skips leaf-key passphrase retrieval for the CSR, but does not skip the CA passphrase lookup.
6. Check the PKCS#12 and SMTP providers separately. The PKCS#12 role reuses a nonempty private-key passphrase or generates a new passphrase when the private key is unencrypted; notification credentials use `notification_mail.smtp_secret_provider`.
7. Check whether discovery will select every requested certificate; the fallback path construction only runs when no matching directories were found.
8. For renewal settings, verify whether the pipeline consumes and persists the requested fields; do not infer working behavior from configuration comments alone.
9. If a target import or signing provider is unimplemented, state the limitation and distinguish implementation work from configuration work.

## Change and validate

1. Make the smallest change that satisfies the request, preserving unrelated certificate definitions and runtime state. Follow applicable repository and Ansible instructions.
	For certificate `config.yml` files, preserve the section and field comments from `roles/pki/templates/config.yml.j2` for every field present.
2. Never place private keys, passphrases, tokens, or credentials in configuration, prompts, or output. Keep secret values in the configured provider and avoid enabling debug output that can reveal secrets.
3. Do not edit the generated certificate database, lock files, backups, or generated key and certificate material as a substitute for changing their source configuration or owning code.
4. Run the narrowest available non-destructive checks, such as YAML parsing, relevant linting, or Ansible syntax checks. Inspect affected playbook and role behavior when a static check cannot exercise dynamic includes.
5. Obtain explicit authorization before live issuance, renewal, import, controller preparation, or other operations that alter secrets, certificate files, trust stores, or remote systems. Do not assume Ansible check mode is side-effect-free.
6. When live execution is authorized, constrain the intended target and inspect per-certificate and per-target results; some tasks catch failures and continue.
7. Report changed files, validation results, remaining limitations, and whether issuance or deployment actually occurred.
8. After creating or changing a certificate definition, update `extra-vars.yml` to select the intended domain, environment, certificates, and path or year when needed. Preserve commented alternatives and unrelated settings.
9. Provide the exact command for the next operation from the repository root, using `ansible-playbook <playbook>.yml -e @extra-vars.yml`. Identify remaining active settings that could select unintended targets or expose secrets.
10. State the command's prerequisites and side effects without running it unless authorized.
