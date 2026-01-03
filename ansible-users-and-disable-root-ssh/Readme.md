# Ansible – Users and Disable Root SSH

This playbook creates users with SSH keys and disables root login over SSH.

## What does this do?
- Creates one or more users defined in `vars.yml`
- Installs SSH public keys for those users
- Grants sudo access
- Disables root SSH login
- Forces key-based authentication

## Prerequisites

1. A non-root user (`ansible`) on the target host with:
   - SSH access
   - Membership in the sudo group
   - Passwordless sudo (NOPASSWD)

2. SSH access from the control machine (Kali):
   - You must be able to SSH as `ansible` without password:
     ```bash
     ssh ansible@IP_DEL_SERVIDOR
     ```
   - And you need ssh-copy-id
    ```bash
    ssh-copy-id ansible@192.168.245.131
    ```

3. SSH public key:
   - Generate on the control machine if you don't have one:
     ```bash
     ssh-keygen -t ed25519
     ```
   - Copy the public key from `~/.ssh/id_ed25519.pub`
   - Paste it when prompted by the playbook

> Ansible does **not** manage initial SSH access. Make sure the user can connect manually first.

## Usage

```bash
ansible-playbook -i inventory.ini playbook.yml
