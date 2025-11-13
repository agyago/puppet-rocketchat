# Puppet Rocket.Chat Module

A Puppet module for deploying Rocket.Chat with Docker Compose and MongoDB 7.0.

## Overview

Rocket.Chat is an open-source team collaboration platform. This Puppet module provides a secure, production-ready deployment using:
- **Rocket.Chat**: Latest version from the official registry (registry.rocket.chat)
- **MongoDB 7.0**: Modern NoSQL database with replica set configuration
- **Nginx**: Reverse proxy with SSL/TLS support
- **Docker & Docker Compose**: Container orchestration

Learn more about Rocket.Chat:
- GitHub: https://github.com/RocketChat/Rocket.Chat
- Documentation: https://docs.rocket.chat
- Desktop Apps: https://rocket.chat/download

## Table of Contents

1. [Description](#description)
2. [Requirements](#requirements)
3. [Setup](#setup)
4. [Usage](#usage)
5. [What's New](#whats-new)

## Description

This module deploys a secure Rocket.Chat instance with:
- MongoDB 7.0 replica set with authentication
- Self-signed SSL certificates (easily replaceable with your own)
- Nginx reverse proxy configuration
- Systemd service management
- Encrypted secrets using eyaml

## Requirements

### System Requirements
- Docker Engine 20.10+
- Docker Compose v2.0+
- Puppet 7.0 or higher
- 2GB RAM minimum (4GB recommended)
- 10GB disk space

### Supported Operating Systems
- Red Hat Enterprise Linux 8, 9
- CentOS 7, 8, 9
- Oracle Linux 7, 8, 9
- Ubuntu 20.04, 22.04, 24.04
- Debian 10, 11, 12

### Puppet Dependencies
- voxpupuli/hiera-eyaml >= 3.0.0

## Setup

### SELinux Configuration

**Important**: SELinux must be set to permissive mode to avoid permission issues with Docker volumes.

Check your SELinux status:
```bash
/opt/puppetlabs/bin/facter os.selinux
```

Set to permissive mode:
```bash
setenforce 0
```

Or permanently modify `/etc/selinux/config` to set `SELINUX=permissive`.

Without this, you may encounter errors like:
```
mongodb | find: '/data/db': Permission denied
mongodb | chown: changing ownership of '/data/db': Permission denied
```

### Installing eyaml (Required for Encrypted Secrets)

Add to your Puppetfile:
```ruby
mod 'voxpupuli/hiera-eyaml', '>= 3.0.0'
```

Or install manually: https://log-it.tech/2017/05/29/install-eyaml-module-on-puppet-master/

## Usage

### 1. Configure Encrypted Secrets

Edit `data/secrets.yaml` with your encrypted credentials.

Encrypt values using eyaml:

```bash
# Encrypt usernames
/usr/local/bin/eyaml encrypt --pkcs7-public-key=/etc/puppetlabs/puppet/eyaml/public_key.pkcs7.pem -o string -s "username"

# Encrypt passwords (interactive)
/usr/local/bin/eyaml encrypt --pkcs7-public-key=/etc/puppetlabs/puppet/eyaml/public_key.pkcs7.pem -o string -p

# Encrypt files (e.g., SSL certificates)
/usr/local/bin/eyaml encrypt --pkcs7-public-key=/etc/puppetlabs/puppet/eyaml/public_key.pkcs7.pem -o string -f certificate.crt
```

### 2. Apply the Puppet Module

```bash
puppet agent -t
```

### 3. Verify Installation

Check the Rocket.Chat service:
```bash
systemctl status rocketchat
```

Expected output:
```
● rocketchat.service - Rocketchat
   Loaded: loaded (/etc/systemd/system/rocketchat.service; enabled)
   Active: active (running)
```

Check Docker containers:
```bash
docker ps
```

Expected output:
```
CONTAINER ID   IMAGE                                          STATUS                   PORTS
abc123def456   registry.rocket.chat/rocketchat/rocket.chat   Up 5 minutes (healthy)   0.0.0.0:3000->3000/tcp
789ghi012jkl   mongo:7.0                                      Up 5 minutes (healthy)   0.0.0.0:27017->27017/tcp
```

### 4. Access Rocket.Chat

Open your browser and navigate to:
```
https://your-server-hostname
```

Complete the initial setup wizard to configure your Rocket.Chat instance.

## What's New

### Version 1.0.0 (2025)

This major update brings the module up to date with modern Rocket.Chat deployments:

**Updated Components:**
- **MongoDB 7.0**: Upgraded from MongoDB 4.2 (required for Rocket.Chat 7.x+)
- **Rocket.Chat Image**: Now using official registry (`registry.rocket.chat/rocketchat/rocket.chat`)
- **Docker Compose**: Updated to version 3.8 with modern configuration
- **Health Checks**: Updated to use `mongosh` instead of deprecated `mongo` shell

**Improved Features:**
- Added restart policies (`unless-stopped`) for better container management
- Enhanced health check configuration with proper timeouts and retries
- Added deployment tracking environment variables
- Improved metadata with expanded OS support (Ubuntu, Debian)
- Updated Puppet version requirements (7.0 - 9.0)

**Security:**
- Maintained authentication and replica set configuration
- SSL/TLS support with Nginx reverse proxy
- Encrypted secrets management with eyaml

**Breaking Changes:**
- Requires Puppet 7.0+ (was 6.21+)
- Uses MongoDB 7.0 (migration from 4.2 may require intermediate upgrades)
- Docker Compose v2 format

For upgrade instructions from older versions, please see the [Migration Guide](MIGRATION.md).

