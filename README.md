# softether Installation Guide

softether is a free and open-source multi-protocol VPN server. SoftEther supports multiple VPN protocols including SSL-VPN, L2TP/IPsec, OpenVPN, and Microsoft SSTP

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 512MB minimum
  - Storage: 200MB for installation
  - Network: Multiple protocols
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 443 (default softether port)
  - Ports 992, 1194, 5555
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install softether
sudo dnf install -y softether-vpnserver

# Enable and start service
sudo systemctl enable --now softether-vpnserver

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
vpnserver --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install softether
sudo apt install -y softether-vpnserver

# Enable and start service
sudo systemctl enable --now softether-vpnserver

# Configure firewall
sudo ufw allow 443

# Verify installation
vpnserver --version
```

### Arch Linux

```bash
# Install softether
sudo pacman -S softether-vpnserver

# Enable and start service
sudo systemctl enable --now softether-vpnserver

# Verify installation
vpnserver --version
```

### Alpine Linux

```bash
# Install softether
apk add --no-cache softether-vpnserver

# Enable and start service
rc-update add softether-vpnserver default
rc-service softether-vpnserver start

# Verify installation
vpnserver --version
```

### openSUSE/SLES

```bash
# Install softether
sudo zypper install -y softether-vpnserver

# Enable and start service
sudo systemctl enable --now softether-vpnserver

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
vpnserver --version
```

### macOS

```bash
# Using Homebrew
brew install softether-vpnserver

# Start service
brew services start softether-vpnserver

# Verify installation
vpnserver --version
```

### FreeBSD

```bash
# Using pkg
pkg install softether-vpnserver

# Enable in rc.conf
echo 'softether-vpnserver_enable="YES"' >> /etc/rc.conf

# Start service
service softether-vpnserver start

# Verify installation
vpnserver --version
```

### Windows

```bash
# Using Chocolatey
choco install softether-vpnserver

# Or using Scoop
scoop install softether-vpnserver

# Verify installation
vpnserver --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/softether-vpnserver

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
vpnserver --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable softether-vpnserver

# Start service
sudo systemctl start softether-vpnserver

# Stop service
sudo systemctl stop softether-vpnserver

# Restart service
sudo systemctl restart softether-vpnserver

# Check status
sudo systemctl status softether-vpnserver

# View logs
sudo journalctl -u softether-vpnserver -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add softether-vpnserver default

# Start service
rc-service softether-vpnserver start

# Stop service
rc-service softether-vpnserver stop

# Restart service
rc-service softether-vpnserver restart

# Check status
rc-service softether-vpnserver status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'softether-vpnserver_enable="YES"' >> /etc/rc.conf

# Start service
service softether-vpnserver start

# Stop service
service softether-vpnserver stop

# Restart service
service softether-vpnserver restart

# Check status
service softether-vpnserver status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start softether-vpnserver
brew services stop softether-vpnserver
brew services restart softether-vpnserver

# Check status
brew services list | grep softether-vpnserver
```

### Windows Service Manager

```powershell
# Start service
net start softether-vpnserver

# Stop service
net stop softether-vpnserver

# Using PowerShell
Start-Service softether-vpnserver
Stop-Service softether-vpnserver
Restart-Service softether-vpnserver

# Check status
Get-Service softether-vpnserver
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream softether-vpnserver_backend {
    server 127.0.0.1:443;
}

server {
    listen 80;
    server_name softether-vpnserver.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name softether-vpnserver.example.com;

    ssl_certificate /etc/ssl/certs/softether-vpnserver.example.com.crt;
    ssl_certificate_key /etc/ssl/private/softether-vpnserver.example.com.key;

    location / {
        proxy_pass http://softether-vpnserver_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName softether-vpnserver.example.com
    Redirect permanent / https://softether-vpnserver.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName softether-vpnserver.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/softether-vpnserver.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/softether-vpnserver.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:443/
    ProxyPassReverse / http://127.0.0.1:443/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend softether-vpnserver_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/softether-vpnserver.pem
    redirect scheme https if !{ ssl_fc }
    default_backend softether-vpnserver_backend

backend softether-vpnserver_backend
    balance roundrobin
    server softether-vpnserver1 127.0.0.1:443 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R softether-vpnserver:softether-vpnserver /etc/softether-vpnserver
sudo chmod 750 /etc/softether-vpnserver

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status softether-vpnserver

# View logs
sudo journalctl -u softether-vpnserver -f

# Monitor resource usage
top -p $(pgrep softether-vpnserver)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/softether-vpnserver"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/softether-vpnserver-backup-$DATE.tar.gz" /etc/softether-vpnserver /var/lib/softether-vpnserver

echo "Backup completed: $BACKUP_DIR/softether-vpnserver-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop softether-vpnserver

# Restore from backup
tar -xzf /backup/softether-vpnserver/softether-vpnserver-backup-*.tar.gz -C /

# Start service
sudo systemctl start softether-vpnserver
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u softether-vpnserver -n 100
sudo tail -f /var/log/softether-vpnserver/softether-vpnserver.log

# Check configuration
vpnserver --version

# Check permissions
ls -la /etc/softether-vpnserver
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 443

# Test connectivity
telnet localhost 443

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep softether-vpnserver)

# Check disk I/O
iotop -p $(pgrep softether-vpnserver)

# Check connections
ss -an | grep 443
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  softether-vpnserver:
    image: softether-vpnserver:latest
    ports:
      - "443:443"
    volumes:
      - ./config:/etc/softether-vpnserver
      - ./data:/var/lib/softether-vpnserver
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update softether-vpnserver

# Debian/Ubuntu
sudo apt update && sudo apt upgrade softether-vpnserver

# Arch Linux
sudo pacman -Syu softether-vpnserver

# Alpine Linux
apk update && apk upgrade softether-vpnserver

# openSUSE
sudo zypper update softether-vpnserver

# FreeBSD
pkg update && pkg upgrade softether-vpnserver

# Always backup before updates
tar -czf /backup/softether-vpnserver-pre-update-$(date +%Y%m%d).tar.gz /etc/softether-vpnserver

# Restart after updates
sudo systemctl restart softether-vpnserver
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/softether-vpnserver

# Clean old logs
find /var/log/softether-vpnserver -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/softether-vpnserver
```

## Additional Resources

- Official Documentation: https://docs.softether-vpnserver.org/
- GitHub Repository: https://github.com/softether-vpnserver/softether-vpnserver
- Community Forum: https://forum.softether-vpnserver.org/
- Best Practices Guide: https://docs.softether-vpnserver.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
