
## Prerequisites

* Windows 10/11
* CPU capable of Virtualization
  * *sometimes it must be enabled in BIOS*
* Latest Nvidia Driver for your GPU/s
* Latest miner package, [mcmminer-v2.4.3](https://github.com/chrisdigity/mochimo-binaries/releases/download/20230807T0000/mcmminer-v2.4.3.ubuntu-20.04.cuda-11.4.4-470.82.01.tar.gz)
* Mining Address file `maddr.dat` (Legacy Export from Mojo)


## Install Ubuntu on Windows Subsystem for Linux

Run Powershell as an Administrator...  
Easiest way is to Right-Click the Windows Start button and select either:
* Windows Powershell (admin), or
* Terminal (admin)

Ensure the VirtualMachinePlatform feature is enabled, using the terminal:
```
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```

Install Windows Subsystem for Linux and Ubuntu, using the terminal:
```
wsl --install Ubuntu
```
<sup>*if the Ubuntu installation asks for a username, abort with Ctrl+C*</sup>

## Open a Linux shell

Use the Windows File Explorer to open the directory containing your Mining Address and the Miner package. Once inside, HOLD "Shift" and "Right-Click" on any blank space within the folder. In the Menu, select "Open Linux shell here".

## Extract the Miner package

Using the Linux shell:
```
tar zxvf mcmminer-v2.4.3*
```

## Miner Usage

The miner has 3 modes of operation:
* Headless mode - uses any host from the Mochimo Network (on rotation)
* Solo mode - uses a specific host or hosts
* Pool mode - uses a pool or proxy client host

For Headless Mode, using the Linux shell:
```
LD_LIBRARY_PATH=. ./mcmminer -m maddr.dat
```

For Solo Mode, using the Linux shell:
```
LD_LIBRARY_PATH=. ./mcmminer -m maddr.dat -h <node_IPv4_address>
```

For Pool Mode, using the Linux shell:
```
LD_LIBRARY_PATH=. ./mcmminer -m maddr.dat -P localhost -p <pool_or_proxy_port>
```
<sup>*additionally, for the illamanudi pool, the Proxy Client MUST be running*</sup>

## Run into issues?

Let us know on [Discord](https://discord.mochimo.org).
