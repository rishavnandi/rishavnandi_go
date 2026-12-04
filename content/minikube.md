---
title: "Install Minikube on WSL2"
date: "2023-01-03"
description: "Install Minikube on WSL2 with Docker Desktop as the driver, then download kubectl."
category: 'Tutorial'
writing: false
published: true
tags: ["docker", "kubernetes", "minikube", "wsl2"]
---

Minikube runs a Kubernetes cluster on your machine. This guide installs it on WSL2
with Docker Desktop as the driver, then downloads `kubectl`.

## Prerequisites

You need:

- WSL2 installed and configured
- Docker Desktop installed and configured on Windows
- curl installed

## Enable systemd

Minikube requires systemd to manage the cluster. Enable systemd in WSL2 by adding
this configuration to `/etc/wsl.conf`.

Create `/etc/wsl.conf`:

```bash
sudo touch /etc/wsl.conf
```

Add these lines to the file:

```bash
[boot]
systemd=true
```

Restart WSL2 from PowerShell:

```powershell
wsl.exe --shutdown
```

## Install Minikube

Download Minikube:

```bash
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Make the binary executable:

```bash
chmod +x minikube
```

Move it to `/usr/local/bin/`:

```bash
sudo mv minikube /usr/local/bin/
```

Set Docker as the driver:

```bash
minikube config set driver docker
```

## Download kubectl

Download `kubectl` to the current directory:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

## Start Minikube

Start Minikube:

```bash
minikube start
```

Check that it is running:

```bash
minikube status
```

## Stop Minikube

Delete the cluster:

```bash
minikube delete
```
