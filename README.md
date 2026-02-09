# WSL Ubuntu Setup

## Overview
Set up Ubuntu 22.04 in WSL and install essential Linux tools. Commands are typed

## Steps
1. Update system packages with `sudo apt update` and `sudo apt upgrade`

Run the system update command:

sudo apt update && sudo apt upgrade -y

![Terminal window showing sudo apt update command being executed. Package repository metadata is being downloaded from ubuntu.com and security.ubuntu.com repositories. Repository indexes are being read and refreshed. Status messages confirm the system is checking for available package updates with progress indicators visible](images/system-update.png)

![Terminal window showing sudo apt upgrade command completing successfully. Multiple packages are being unpacked and installed with progress bars advancing. Status messages confirm the completion of package updates and installation of system upgrades. The terminal displays detailed output of each package being processed](images/system-upgrade.png)

2. Install git, curl, vim, htop

sudo apt install git curl wget htop -y

![Terminal window executing the sudo apt install git curl wget htop -y command. Four tools are being installed: git version control system, curl data transfer utility, wget file downloader, and htop system monitor. Progress indicators and status messages display as each package is selected, downloaded, unpacked, and configured on the system](images/install-packages.png)

3. Verify installation using `--version`

git --version

![Terminal window showing git --version command output. The command returns: git version 2.34.1. This output confirms successful installation of the git version control system on the Ubuntu system](images/git-version.png)

4. Monitor System Resources with htop

htop

![Htop system monitor application running in terminal. The interface displays real-time system resource information including CPU usage, memory consumption, and a list of running processes with their respective resource utilization. The display uses a text-based interface with colors to highlight different elements and process information](images/htop-running.png)


## Learning Outcomes
- Linux system basics
- Tool installation & verification
- System Resource Monitoring with htop





