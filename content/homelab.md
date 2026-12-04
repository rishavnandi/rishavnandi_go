---
title: "Automate your homelab setup with Ansible"
date: "2023-03-23"
description: "An Ansible playbook for deploying Docker services to a Linux homelab."
category: 'Tutorial'
writing: false
published: true
tags: ["ansible", "homelab", "docker"]
---

This guide uses an Ansible playbook to configure a Linux homelab and deploy Docker services.

## Prerequisites

You need:

* A Linux server running a Debian- or RHEL-based distribution, such as Ubuntu, Debian, CentOS, or Fedora
* Ansible and `github3.py` installed on your local machine
* The [Ansible homelab playbook](https://github.com/rishavnandi/ansible_homelab)

## Install Ansible and clone the repository

Install Ansible and `github3.py`:

```bash
sudo apt update
sudo apt install python3-pip
pip3 install ansible github3.py
```

Clone the playbook repository:

```bash
git clone https://github.com/rishavnandi/ansible_homelab.git
```

## Configure Ansible

Add your server to the inventory and set its SSH user and private-key path:

```yaml
[homeserver]
<ip_address>

[homeserver:vars]
ansible_user = <username>
ansible_ssh_private_key_file = <path_to_private_key>
```

Replace `<ip_address>`, `<username>`, and `<path_to_private_key>` with values for your server and local key. For password authentication, use `ansible_ssh_pass` instead:

```yaml
ansible_ssh_pass = <password>
```

Set `<password>` to the server's SSH password.

Set these variables in `group_vars/all`:

```yaml
username: <username>

ip_address: <ip_address>

puid: "<puid>"

pgid: "<pgid>"

timezone: <timezone>

wg_password: <wg_password>

codeserver_password: <codeserver_password>
```

Set `username` and `ip_address` to your server's values. Set `puid` and `pgid` to the values from `id`. Set `timezone` to your timezone. Enter the WireGuard and Code Server passwords.

Get your PUID and PGID by running:

```bash
id
```

## Run the playbook

Run:

```bash
ansible-playbook main.yml
```
