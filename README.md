
# WSL FTP Traffic Analysis Lab

## Overview

A hands-on networking and IT support lab focused on
FTP server configuration, packet capture, network
troubleshooting and plaintext protocol security.

## Objectives

- Configure an FTP server in WSL2.
- Test FTP connectivity and file transfers.
- Investigate packet capture limitations.
- Analyse FTP traffic using tcpdump.
- Understand the security risks of unencrypted FTP.

## Environment

| Component | Technology |
|---|---|
| Host OS | Windows 11 |
| Linux Environment | WSL2 / Ubuntu |
| FTP Server | vsftpd |
| FTP Client | Ubuntu / Windows PowerShell |
| Packet Analysis | Wireshark / tcpdump |
| Firewall | Windows Defender Firewall |

## 1. FTP Server Setup

Installed vsftpd inside Ubuntu.

```bash
sudo apt install vsftpd -y
```

Configured the FTP server and created a sample file
named coffee.txt for transfer testing.

## 2. FTP Service Troubleshooting

### Problem

The vsftpd service failed to start.

### Investigation

Checked the service status.

```bash
sudo systemctl status vsftpd
```

![FTP Service Error](screenshots/vsftpd-service-error.png)

Ran vsftpd directly to investigate the configuration error.

```bash
sudo vsftpd /etc/vsftpd.conf
```

![FTP Configuration Error](screenshots/vsftpd-config-error.png)

### Resolution

Corrected the configuration issue and restarted
the FTP service.

```bash
sudo systemctl restart vsftpd
```

## 3. Network Configuration

Identified the WSL network interface and IP address.

```bash
ip a
```

![WSL Network Interface](screenshots/wsl-network-interface.png)

## 4. FTP Connectivity Testing

Connected to the FTP server using the FTP client.

```bash
ftp 172.18.1.76
```

Used anonymous authentication in the local lab environment.

Tested directory listing and file retrieval.

```text
ls
get coffee.txt
quit
```

Successfully downloaded the sample file.

## 5. Wireshark Capture Troubleshooting

### Problem

Wireshark did not display the expected FTP traffic
despite a successful file transfer.

Applied the following display filter:

```text
tcp.port == 21
```

![Wireshark Capture Issue](screenshots/wireshark-capture-issue.png)

### Investigation

Considered how the WSL2 virtual network architecture
and capture interface affected packet visibility.

### Resolution

Switched to tcpdump inside WSL to capture traffic
directly on the Linux network interface.

## 6. Packet Capture Using tcpdump

Installed tcpdump after identifying that it was
not available in the Linux environment.

```bash
sudo apt install tcpdump
```

Started capturing FTP control traffic on eth0.

```bash
sudo tcpdump -i eth0 tcp port 21 -A
```

![tcpdump Setup](screenshots/tcpdump-setup.png)

Established an FTP connection from Windows PowerShell
and successfully captured FTP commands and responses.

![FTP Packet Capture](screenshots/ftp-packet-capture.png)

## 7. Windows Defender Firewall

Encountered a Windows Defender Firewall permission
prompt during FTP connectivity testing.

Allowed the connection for the lab and verified
successful communication.

## 8. Security Findings

Standard FTP does not encrypt its control or data
connections.

This creates potential security risks including:

- Exposure of authentication credentials.
- Exposure of FTP commands and responses.
- Exposure of transferred file contents.
- Network eavesdropping.

SFTP and FTPS provide encrypted alternatives
for production environments.

Anonymous FTP access was used solely for this lab.

## Results

- Successfully configured an FTP server in WSL2.
- Diagnosed and resolved an FTP service startup error.
- Successfully retrieved a test file.
- Investigated Wireshark packet visibility limitations.
- Captured FTP traffic using tcpdump.
- Demonstrated the security risks of plaintext FTP.

## Skills Demonstrated

- Linux administration
- WSL2
- FTP server configuration
- TCP/IP networking
- Wireshark
- tcpdump
- Packet capture and analysis
- Service troubleshooting
- Windows Defender Firewall
- Network security fundamentals
- Technical documentation

## Project Information

- Project type: Personal hands-on IT lab
- Completed: January 7, 2026
- Lab duration: 1 hour 5 minutes
