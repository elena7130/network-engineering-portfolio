# Project 04 — Network Automation Backup

## Project Overview

Develop a scripted automation process to collect and store device configurations from network devices over SSH.

## Business Scenario

A network team wants reliable backups of router and switch configuration files to support change management and disaster recovery.

## Network Topology

- Multiple network devices accessible via SSH
- Central automation host running Python scripts
- Configuration repository or archive folder for saved backups

## Technologies Used

- Python scripting
- Netmiko for SSH device connectivity
- Text parsing and file I/O
- Basic logging and error handling
- CSV or YAML inventory management

## Configuration Highlights

- Automated connection to devices using credentials and inventory data
- Executed `show running-config` commands remotely
- Stored configurations in timestamped backup files
- Added logging for success/failure and retry behavior

## Verification Results

- Verified successful SSH connections to sample devices
- Confirmed configuration output saved to archive files
- Validated file naming and timestamp consistency
- Ensured the script handled common authentication and network errors

## Lessons Learned

- Automate repetitive tasks to reduce risk and improve consistency
- Secure credentials appropriately and avoid plaintext storage
- Validate backups periodically instead of only collecting them
- Start simple and expand automation safely over time
