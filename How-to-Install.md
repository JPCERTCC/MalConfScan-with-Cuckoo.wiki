**[1.Install MalConfScan](#1-install-malconfscan)**  
**[2.Install MalConfScan-with-Cuckoo](#2-install-malconfscan-with-cuckoo)**  

> **We recommend you to setup MalConfScan and MalConfScan-with-Cuckoo under `virtualenv`.**
## 1. Install MalConfScan
Install MalConfScan into your Cuckoo server.
Please check [this page](https://github.com/JPCERTCC/MalConfScan/wiki/How-to-Install) to install MalConfScan. 

## 2. Install MalConfScan-with-Cuckoo
The manual in this page is based on following document.

[Development with the Python Package | Cuckoo Sandbox Docs](https://cuckoo.sh/docs/development/package.html)

### 2.1. Clone MalConfScan-with-Cuckoo from GitHub.

`$ git clone https://github.com/jpcertcc/malconfscan-with-cuckoo.git`

###  2.2. Clone Cuckoo from GitHub.

`$ git clone -b 2.0.6 https://github.com/cuckoosandbox/cuckoo.git`

### 2.3. Patch Cuckoo
Move to git root of Cuckoo.

`$ cd cuckoo`

Patch cuckoo with `malconfscan.patch`

`$ patch -p1 < ../MalConfScan-with-Cuckoo/malconfscan.patch`

### 2.4. Install requirement for Cuckoo
Please read the following document.

[Requirements | Cuckoo Sandbox Docs](https://cuckoo.sh/docs/development/package.html)

### 2.5. Install Cuckoo
Move to git root of Cuckoo
`$ cd [git-root-of-Cuckoo]`

`$ python stuff/monitor.py`

`$ python setup.py sdist develop`

### 2.6. Create Cuckoo Working Directory

`$ cuckoo --cwd /opt/cuckoo`

For more detail please check the official document.

[Create Cuckoo Working Directory | Cuckoo Sandbox Docs](https://cuckoo.sh/docs/installation/host/cwd.html)

### 2.7. Configuration for MalConfScan-with-Cuckoo
You need to configure following files to be able to run MalConfScan-with-Cuckoo.

#### Activate MalConfScan plugin

 - /opt/cuckoo/conf/memory.conf

>  [malconfscan]<br>
>  enabled = **yes**<br>
>  filter = no<br>

#### Activate memory analysis

- /opt/cuckoo/conf/processing.conf

> [memory]<br>
> \# Create a Memory dump of the entire Virtual Machine. This memory dump will<br>
> \# then be analyzed using Volatility to locate interesting events that can be<br>
> \# extract from memory.<br>
> enabled = **yes**<br>

#### Set your sandbox machine's OS profile
Choose your sandbox machine's OS profile from the following site and set it into the configuration file.

[Profile List | Volatility wiki - GitHub](https://github.com/volatilityfoundation/volatility/wiki/2.6-Win-Profiles#profile-lists)

- /opt/cuckoo/conf/[your_vm_software].conf

> osprofile = **[your_sandbox_machine's_OS_profile]**

OR

- /opt/cuckoo/conf/memory.conf

> [basic]<br>
> \# profile to avoid wasting time identifying it<br>
> guest_profile = **[your_sandbox_machine's_OS_profile]**

### 2.8. Other settings
Please read the official document to setup hosts, server, network, etc...

[Installation | Cuckoo Sandbox Docs](https://cuckoo.sh/docs/installation/index.html)
