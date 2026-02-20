# Calopsys Ansible Collection - backups

An Ansible collection for backup management.

## Roles

| Role | Description |
|------|-------------|
| [restic](roles/restic/) | Installs and configures restic backup client |

## Requirements

- Ansible Core >= 2.18.0
- Target: Debian-based systems

## Installation

Create a `galaxy_requirements.yml` file:

```yaml
collections:
  - name: git@github.com:calopsys/ansible-collection-backups.git
    type: git
    version: "1.0.0"
```

Then run:
```bash
ansible-galaxy collection install -r galaxy_requirements.yml
```

## Usage

```yaml
- name: "Deploy restic backup."
  hosts: all
  roles:
    - role: calopsys.backups.restic
```

## Role Variables

Each role has its own set of variables documented in the respective `REFERENCE.md` files:
- [restic](roles/restic/REFERENCE.md)

## Development

### Testing
```bash
make test.sanity              # Run ansible-test sanity
make molecule                 # Run molecule tests for all roles
make molecule role=restic     # Run molecule tests for a specific role
make test                     # Run lint, sanity, and molecule tests
```

Molecule tests use podman and include idempotency verification (runs the role twice to ensure no changes on second run).

### Building
```bash
make build
```

### Documentation
```bash
make docs
make docs role=restic
```

## License

MIT License - see [LICENSE](LICENSE) for details.
