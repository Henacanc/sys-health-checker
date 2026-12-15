# sys-health-checker

A system health checker script for Linux. Reports CPU, RAM, disk, network, services, firewall status, and more — with optional rootkit scanning and auto-restart of failed services.

## Features

- System summary via `neofetch`
- CPU usage and RAM load
- Swap and disk usage
- Network interfaces and internet connectivity check
- Active service status (configurable service list)
- Failed service detection with optional auto-restart
- Package update count (`apt` and `dnf` support)
- Firewall status (`ufw` or `firewalld`)
- Logged-in users
- Top 5 memory-hungry processes
- Rootkit scan via `chkrootkit` (if installed)

## Requirements

| Tool | Purpose | Install |
|---|---|---|
| `neofetch` | System summary | `sudo apt install neofetch` |
| `chkrootkit` | Rootkit scanner *(optional)* | `sudo apt install chkrootkit` |

Standard tools (`systemctl`, `ip`, `ping`, `free`, `df`, `ps`, `top`, `who`) are pre-installed on most Linux systems.

## Installation

```bash
git clone https://github.com/Henacanc/sys-health-checker.git
cd sys-health-checker
chmod +x sys-health-checker.sh
```

## Usage

```bash
./sys-health-checker.sh
```

## Configuration

Edit the `SERVICES` array at the top of the script to define which services are critical on your system:

```bash
SERVICES=(ssh apache2 nginx mysql)
```

The script will check whether each listed service is active and prompt you to restart any that have failed.

## Scheduled Runs

To run the health check automatically every day and log the output:

```bash
crontab -e
# Add:
@daily /path/to/sys-health-checker.sh >> /var/log/sys-health.log 2>&1
```

## Security Note

The script reads system information and can restart failed services using `sudo systemctl`. Run with appropriate privileges.

## Author

[Henacanc](https://github.com/Henacanc)
