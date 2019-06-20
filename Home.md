# MalConfScan-with-Cuckoo wiki
 **MalConfScan-with-Cuckoo** is a [Cuckoo Sandbox](https://cuckoosandbox.org/) plugin extracts configuration data of known malware. Cuckoo Sandbox is an open-source automated malware analysis system. This plugin searches for known malware in the sandbox's memory images and dumps the configuration data. This plugin integrates [MalConfScan](https://github.com/JPCERTCC/MalConfScan) into your Cuckoo Sandbox and analyzes the memory dump in each analysis session. Before activating the plugin, you need to install  [Volatility](https://github.com/volatilityfoundation/volatility), [Yara](http://virustotal.github.io/yara/) and, MalConfScan to your Cuckoo server.

## Screenshot

![Himawari Cuckoo](https://github.com/JPCERTCC/MalConfScan-with-Cuckoo/blob/master/img/himawari-cuckoo.png)


 Screenshot: Sample report of [Himawari(a variant of RedLeaves)](https://blogs.jpcert.or.jp/en/2017/04/redleaves---malware-based-on-open-source-rat.html) in Cuckoo

## Supported Malware Families
  MalConfScan with Cuckoo can dump the following malware configuration data, decoded strings or DGA domains:

  - [x] Ursnif  
  - [x] Emotet  
  - [x] Smoke Loader    
  - [x] PoisonIvy
  - [x] CobaltStrike
  - [x] NetWire
  - [x] PlugX
  - [x] RedLeaves / Himawari / Lavender / Armadill / zark20rk
  - [x] TSCookie
  - [x] TSC_Loader
  - [x] xxmm  
  - [x] Datper  
  - [x] Ramnit  
  - [x] HawkEye  
  - [x] Lokibot
  - [x] Bebloh (Shiotob/URLZone)
  - [x] AZORult
  - [x] NanoCore RAT
  - [x] AgentTesla   
  - [x] FormBook
  - [x] NodeRAT (https://blogs.jpcert.or.jp/ja/2019/02/tick-activity.html)
  - [x] njRAT
  - [x] TrickBot
  - [x] Remcos
  - [ ] Pony

## Manual
### 1. [Home](Home)
### 2. [How to Install](how-to-install)
### 3. [How to add Volatility Plugin into Cuckoo](How-to-add-Volatility-Plugin-into-Cuckoo)
### 4. [How to Use](how-to-use)
### 5. [Sample Reports](sample-reports)