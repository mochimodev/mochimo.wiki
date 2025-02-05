**Mochimo Miner v3.0.0** is only capable of mining SOLO and requires a "PUSH" capable **Mochimo Node** to connect to. Typically, running a Node on a VPS is more reliable, but this guide will cover the additional setup requirements for running a Node on WSL as well. Depending on your success with forwarding ports on your router (we can only direct you to this information) and your ISP's service configuration for your account, running a local Node MAY NOT be possible. For some, a VPS is unfortunately the only option.

## Prerequisites

* CPU capable of Virtualization
  * *may require BIOS config; consult your BIOS manual*
* **Windows 11 22H2** *or greater*
* Updated **Windows** Nvidia Drivers
* Mochimo v3.0 Account Tag (Chromium Wallet Extension)

### Things to DEFINITELY NOT DO for WSL

* DO NOT install NVIDIA drivers directly inside WSL
* DO NOT install non-WSL CUDA Toolkit inside WSL
  * *CUDA Toolkits that install NVIDIA Drivers may break your installation*

## Install Windows Subsystem for Linux (Ubuntu-24.04)

Prepare WSL2 configuration for ***mirrored*** networking mode:
* Create a file inside your USER directory: `C:\Users\<USERNAME>\.wslconfig`
* Inside the file, ensure the following setting is configured...
```
[WSL2]
networkingMode=mirrored
```

Run Powershell as an Administrator...  
Easiest way is to Right-Click the Windows Start button and select either:
* Windows Powershell (admin), or
* Terminal (admin)
```powershell
# Ensure the VirtualMachinePlatform feature is enabled:
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```
```sh
# Install Windows Subsystem for Linux (>=2.4.4):
wsl --install --no-distribution # if not already installed
wsl --version # check WSL version is >=2.4.4
wsl --update # if necessary

# Install Ubuntu-24.04 on Windows Subsystem for Linux:
wsl --install Ubuntu-24.04 --no-launch
wsl --manage Ubuntu-24.04 --set-default-user root
wsl -d Ubuntu-24.04 # starts WSL-Ubuntu

# Update Distribution and install package dependencies
apt update && apt install build-essential git -y
```

## Install CUDA Toolkit for WSL-Ubuntu

Select a [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit-archive) that is [compatible](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html#id6) with your Windows NVIDIA Drivers.

Ensure the following CUDA Toolkit target is available...
```
Operating System: Linux
Architecture: x86_64
Distribution: WSL-Ubuntu
Version: 2.0
Installation Type: <user preference>
```
After selecting your preferred installation type, follow the remaining CUDA Toolkit Installer instructions as listed by the website, by copying or typing them into your WSL terminal started earlier.

## Download and Build the Mochimo Miner

Clone the Mochimo Github repository and build the miner within your WSL terminal started earlier:
```sh
git clone https://github.com/mochimodev/mochimo ~/mochimo/
cd ~/mochimo/
# Optional (but RECOMMENDED), update repository to latest tagged version
git fetch && git checkout master && git pull
git checkout $(git describe --tags --abbrev=0)
# Build Mochimo Miner
mkdir -p bin/
# For NVIDIA 10-Series cards, use sm_61...
#  make miner NVCCARGS=-arch=sm_61
# otherwise, use...
make miner
# return to $HOME
cd ~/
```

## Miner Usage

```
~/mochimo/bin/gpuminer -N <node_host> -m <mining_tag>
```
Be sure fill the following options:
* `-N <node_host>` as your Mochimo Node's Hostname or IP address
* `-m <mining_tag>` as your Mochimo Account Tag

*When running your Mochimo Node on the same machine, you can remove the `-N <node_host>` option.*

For additional options, use the `--help` menu:
```sh
~/mochimo/bin/gpuminer --help
```

## Run into issues?

Let us know on [Discord](https://discord.mochimo.org).
