
# Iperf troughput test of esp32 ksz8863 dual Ethernet development board

esp32 Ethernet throughput is generally faster than Wi-Fi.
There are two phisical ports plus one virtual host one in esp32 ksz8863 dual Ethernet ev kit. and the host one will have an IP from router in simple switch example. so I have used Iperf3 between a PC(A router's LAN side) and another PC in esp32 ksz8863 ev kit, specially port #2, wchich is more practical and commonly used in real world. the other way is just Iperf2 between esp32 itself (virtual host) and a PC(A router's LAN side) as the current esp-idf Ethernet iperf example does support Iperf2 only.

if you would like to know esp32 ksz8863 dual Ethernet development board furthermore [**drop by the previous repo**](https://github.com/jnlee4838/esp32-ksz8863-dual-Ethernet).

![esp32_ksz8863rll_ev_kit_1](/images/esp32_ksz8863_0.4_05.png)

![esp32_ksz8863rll_ev_kit_2](/images/esp32_ksz8863rll_ev_kit.png)

Iperf3 test result is amazing.\
It's **nearlly 95 Mbps in both TCP and UDP as well as up and down links**.\
But, Iperf2 test result is a little bit dissapointing. I have tested with Iperf-2.2.1 though, ***you'd better use Iperf2.0.5 !!!, I don't have a time now. anyway, obiously Iperf-2.2.1 is not compatible with the esp32 Iperf example***
I don't still understand the result. I think it is not accurate, in my opinion.

It's ***nearlly 90Mbps in UDP***.\
But in TCP, 33 Mbps in up and 24Mbps in down link.

I have modified the existing Ethernet Iperf example from ESP-IDF SDK a littl bit.\
also i've added couple of lines to check "duplex mode" which affect on throughoutput usually. By the way, if you config "Auto nego" ON by the strap pin, it would be 100T Full duplex even though it is "10M" in the strap pin.


## Test Setup

### Preparation

** Here is a simple diagram **
![esp32_ksz8863_iperf_network_diagram](/images/esp32_ksz8863_iperf_network_diagram.png)

* A router whose WAN or WWAN is off & DHCP server on.

![iperf_esp32_ksz8863_ip_assign](/images/iperf_esp32_ksz8863_ip_assign_03.png)

* LAN Port #1 <--> A laptop where Iperf-2.2.1 & Iperf3 are installed.

* LAN Port #2 <--> Port #1 esp32_ksz8863rll_ev_kit Port #2 <--> Another laptop where Iperf-2.2.1 & Iperf3, ESP-IDF are installed.


### Caution

* Strap pin config

Please set esp32 ksz8863 dual Ethernet kit's 2 ports to "100T full duplex" by setting the strap pin before input power supply as follows;

![esp32_ksz8863_strap_pin_config](/images/esp32_ksz8863_strap_pin_config.png)

* Full duplex

make sure that you router have got a proper setting as well.

![esp32_ksz8863_full_duplex](/images/esp32_ksz8863_full_duplex.png)

* Iperf3 is different from Iperf2 completely. so the Troughput between the above two laptops are made through Iperf3 as it is latest, more accurate I think. and The laptop in lan port #1 of the router will talk to esp32 (the virtual host interface esp32 ksz8863rll) through Iperf2.
## Porting

### ESP-IDF Extention on VS Code

I have modified esp-idf esp32 ethernt Iperf a little bit, as ksz8863rll doesn't use "esp_eth_int". take a look over the source code, sdkconfig as well as probuild.

### Prepare build

* download the above files and unzip it somewehere you prefer.

* execute VS Code.

* goto "File" > "Open folder..." and select the above "iperf_esp32_ksz8863".

* the folder ".vscode" is depending on your ESP-IDF installation environment. if you don't want to make a lot of errors or warnings during compile. please modify the files at your end first or you can just move it out from the project first. then, after build, paste and modify.

![iperf_esp32_ksz8863_build_entry](/images/iperf_esp32_ksz8863_build_entry.png)

* please click from #1 step by step.

* Set your project path properly.

* Set your ESP-IDF path properly.

* Set the FW upload interface UART.

* Set the FW upload port COMx depending on your pc.

* Set the target device "esp32" and "ESP32 chip (via ESP Prog)".

* Click #6, "SDK Configuration Editor (menuconfig)" and then it takes time and you can see new folders "build" and "managed_compoennts" in the "EXPLORER" window at left side. and also please check the "OUTPUT" window in bottom side of your VS Code that will tell whether your config is correct or not. hopefully no problems at all!

* you could see "SDK Configutation editor" window in your VS Code.

* we will modify couple of parameters only.

   * --> Type "cpu" in the top search box" and find "CPU Frequency" to "240MHz".

![esp32_ksz8863_menuconfig_01](/images/esp32_ksz8863_menuconfig_01.png)

   * --> Type "flash" and find "Flash size" to "4M".

![esp32_ksz8863_menuconfig_02](/images/esp32_ksz8863_menuconfig_02.png)

   * --> Click "Example Configuration" make sure "Store command history in flash" checked and find "Enable external RMII clock oscillator" unchecked.

![Iperf_esp32_ksz8863_menuconfig_03](/images/Iperf_esp32_ksz8863_menuconfig_03.png)

   * --> Type "eth" and find "Ethernet" and make sure "Support ESP32 internal EMAC controller" is checked and "RMII clock mode: Input RMII clockfrom external".

![esp32_ksz8863_menuconfig_04](/images/esp32_ksz8863_menuconfig_04.png)

* Done!!! Click "Save".

* Click "build" and try to enjoy a cup of coffee. it takes time depending on your computer performance. anyway, you'd better take a break.

* Congrats if you can see a "Memory Type Usage Summary" in "Terminal" window. otherwise, you should fix some errors and warnings...

* click "Flash Device" icon.

* click "Monitor Device" and see what is going on in that "Terminal".


### ESP-IDF monitor

* the output should be like the following and if you click "ENTER" key, terminal will prompt "**iperf>**"

```bash
  rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
  configsip: 0, SPIWP:0xee
  clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
  mode:DIO, clock div:2
  load:0x3fff0030,len:6268
  ho 0 tail 12 room 4
  load:0x40078000,len:15620
  load:0x40080400,len:4
  --- 0x40080400: _init at ??:?
  load:0x40080404,len:3648
  entry 0x40080610
  I (31) boot: ESP-IDF v5.4.2 2nd stage bootloader
  I (31) boot: compile time Oct 29 2025 11:10:32
  W (31) boot: Unicore bootloader
  I (32) boot: chip revision: v3.1
  I (35) boot.esp32: SPI Speed      : 40MHz
  I (39) boot.esp32: SPI Mode       : DIO
  I (42) boot.esp32: SPI Flash Size : 4MB
  I (46) boot: Enabling RNG early entropy source...
  I (51) boot: Partition Table:
  I (53) boot: ## Label            Usage          Type ST Offset   Length
  I (59) boot:  0 nvs              WiFi data        01 02 00009000 00006000
  I (66) boot:  1 phy_init         RF data          01 01 0000f000 00001000
  I (72) boot:  2 factory          factory app      00 00 00010000 00100000
  I (79) boot:  3 storage          Unknown data     01 81 00110000 00100000
  I (86) boot: End of partition table
  I (89) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=18334h ( 99124) map
  I (130) esp_image: segment 1: paddr=0002835c vaddr=3ff80000 size=0001ch (    28) load
  I (130) esp_image: segment 2: paddr=00028380 vaddr=3ffb0000 size=01d44h (  7492) load
  I (137) esp_image: segment 3: paddr=0002a0cc vaddr=40080000 size=05f4ch ( 24396) load
  I (151) esp_image: segment 4: paddr=00030020 vaddr=400d0020 size=48a34h (297524) map
  I (253) esp_image: segment 5: paddr=00078a5c vaddr=40085f4c size=119a8h ( 72104) load
  I (292) boot: Loaded app from partition at offset 0x10000
  I (292) boot: Disabling RNG early entropy source...
  I (302) cpu_start: Unicore app
  I (302) cpu_start: Single core mode
  I (310) cpu_start: Pro cpu start user code
  I (310) cpu_start: cpu freq: 240000000 Hz
  I (311) app_init: Application information:
  I (312) app_init: Project name:     ethernet_iperf
  I (317) app_init: App version:      1
  I (320) app_init: Compile time:     Oct 29 2025 11:10:05
  I (325) app_init: ELF file SHA256:  070efca8c...
  I (330) app_init: ESP-IDF:          v5.4.2
  I (333) efuse_init: Min chip rev:     v0.0
  I (337) efuse_init: Max chip rev:     v3.99 
  I (341) efuse_init: Chip rev:         v3.1
  I (345) heap_init: Initializing. RAM available for dynamic allocation:
  I (352) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
  I (356) heap_init: At 3FFB3180 len 0002CE80 (179 KiB): DRAM
  I (362) heap_init: At 3FFE0440 len 0001FBC0 (126 KiB): D/IRAM
  I (367) heap_init: At 40078000 len 00008000 (32 KiB): IRAM
  I (372) heap_init: At 400978F4 len 0000870C (33 KiB): IRAM
  I (378) heap_init: At 3FF8001C len 00001FE4 (7 KiB): RTCRAM
  I (384) spi_flash: detected chip: generic
  I (387) spi_flash: flash io: dio
  I (390) main_task: Started on CPU0
  I (390) main_task: Calling app_main()
  W (550) Iperf_esp32_ksz8863: Simple Switch mode Example...
  
  W (550) i2c.master: Please check pull-up resistances whether be connected properly. Otherwise unexpected behavior would happen. For more detailed information, please read docs
  W (560) ksz8863_eth: SW reset resets all Global, MAC and PHY registers!
  I (560) esp_eth.netif.netif_glue: 00:00:00:00:00:00
  I (580) esp_eth.netif.netif_glue: ethernet attached to netif
  I (600) Iperf_esp32_ksz8863: Ethernet Started
  I (600) Iperf_esp32_ksz8863: Ethernet Link Up
  I (600) Iperf_esp32_ksz8863: Ethernet HW Addr 00:00:00:00:00:00
  I (2500) Iperf_esp32_ksz8863: Ethernet Started
  I (2500) Iperf_esp32_ksz8863: Ethernet Link Up Port 1
  I (2500) Iperf_esp32_ksz8863: Ethernet Duplex: Full Duplex
  I (2500) Iperf_esp32_ksz8863: Ethernet HW Addr 00:00:00:00:00:00
  I (4700) Iperf_esp32_ksz8863: Ethernet Started
  I (4700) Iperf_esp32_ksz8863: Ethernet Link Up Port 2
  I (4700) Iperf_esp32_ksz8863: Ethernet Duplex: Full Duplex
  I (4700) Iperf_esp32_ksz8863: Ethernet HW Addr 00:00:00:00:00:00
  
   =======================================================
   |       Steps to Test Ethernet Bandwidth              |
   |                                                     |
   |  1. Enter 'help', check all supported commands      |
   |  2. Wait ESP32 to get IP from DHCP                  |
   |  3. Enter 'ethernet info', optional                 |
   |  4. Server: 'iperf -u -s -i 3'                      |
   |  5. Client: 'iperf -u -c SERVER_IP -t 60 -i 3'      |
   |                                                     |
   =======================================================
  
  
  Type 'help' to get the list of commands.
  Use UP/DOWN arrows to navigate through command history.
  Press TAB when typing command name to auto-complete.
  I (4760) main_task: Returned from app_main()
  iperf> I (5130) esp_netif_handlers: eth ip: 192.168.1.141, mask: 255.255.255.0, gw: 192.168.1.1
  I (5130) Iperf_esp32_ksz8863: Ethernet Got IP Address
  I (5140) Iperf_esp32_ksz8863: ~~~~~~~~~~~
  I (5140) Iperf_esp32_ksz8863: ETHIP:192.168.1.141
  I (5140) Iperf_esp32_ksz8863: ETHMASK:255.255.255.0
  I (5150) Iperf_esp32_ksz8863: ETHGW:192.168.1.1
  I (5150) Iperf_esp32_ksz8863: ~~~~~~~~~~~
  iperf> 
  iperf> 

```
## Iperf3

* please make sure that you have installed Iperf3 on both PC #1 and PC #2 in the above network diagram.

* please make sure that every one in this network has got an IP respectively.

* Iperf3: ***UDP: PC #1 <--> esp32 ksz8863 <--> PC #2***

```bash
  
  C:\iperf>iperf3 -s -i 3
  -----------------------------------------------------------
  Server listening on 5201 (test #1)
  -----------------------------------------------------------
  Accepted connection from 192.168.1.239, port 58343
  [  5] local 192.168.1.125 port 5201 connected to 192.168.1.239 port 50150
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-3.01   sec  32.1 MBytes  89.6 Mbits/sec  0.202 ms  0/23060 (0%)
  [  5]   3.01-6.00   sec  32.1 MBytes  90.0 Mbits/sec  0.202 ms  0/23082 (0%)
  [  5]   6.00-9.01   sec  32.3 MBytes  90.1 Mbits/sec  0.171 ms  0/23220 (0%)
  [  5]   9.01-12.01  sec  32.3 MBytes  90.1 Mbits/sec  0.205 ms  0/23164 (0%)
  [  5]  12.01-15.01  sec  32.1 MBytes  89.9 Mbits/sec  0.207 ms  0/23051 (0%)
  [  5]  15.01-18.01  sec  32.3 MBytes  90.0 Mbits/sec  0.176 ms  0/23166 (0%)
  [  5]  18.01-21.00  sec  32.0 MBytes  89.9 Mbits/sec  0.139 ms  0/22995 (0%)
  [  5]  21.00-24.01  sec  32.4 MBytes  90.2 Mbits/sec  0.188 ms  0/23257 (0%)
  [  5]  24.01-27.01  sec  32.2 MBytes  90.0 Mbits/sec  0.218 ms  0/23122 (0%)
  [  5]  27.01-30.01  sec  32.1 MBytes  90.0 Mbits/sec  0.240 ms  0/23068 (0%)
  [  5]  30.01-30.01  sec  35.6 KBytes   104 Mbits/sec  0.264 ms  0/26 (0%)
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-30.01  sec   322 MBytes  90.0 Mbits/sec  0.264 ms  0/231211 (0%)  receiver
  
  C:\iperf>iperf3 -u -c 192.168.1.125 -i 3 -t 30 -b 100M
  Connecting to host 192.168.1.125, port 5201
  [  5] local 192.168.1.239 port 54893 connected to 192.168.1.125 port 5201
  [ ID] Interval           Transfer     Bitrate         Total Datagrams
  [  5]   0.00-3.00   sec  34.1 MBytes  95.3 Mbits/sec  24521
  [  5]   3.00-6.00   sec  34.2 MBytes  95.7 Mbits/sec  24564
  [  5]   6.00-9.00   sec  34.2 MBytes  95.7 Mbits/sec  24573
  [  5]   9.00-12.00  sec  34.2 MBytes  95.7 Mbits/sec  24581
  [  5]  12.00-15.01  sec  34.3 MBytes  95.7 Mbits/sec  24603
  [  5]  15.01-18.01  sec  34.2 MBytes  95.7 Mbits/sec  24551
  [  5]  18.01-21.00  sec  34.2 MBytes  95.7 Mbits/sec  24540
  [  5]  21.00-24.02  sec  34.4 MBytes  95.7 Mbits/sec  24683
  [  5]  24.02-27.00  sec  34.1 MBytes  95.7 Mbits/sec  24488
  [  5]  27.00-30.00  sec  34.2 MBytes  95.7 Mbits/sec  24548
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-30.00  sec   342 MBytes  95.6 Mbits/sec  0.000 ms  0/245652 (0%)  sender
  [  5]   0.00-30.01  sec   342 MBytes  95.6 Mbits/sec  0.169 ms  22/245652 (0.009%)  receiver
  
  iperf Done.

```


* Iperf3: ***TCP: PC #1 <--> esp32 ksz8863 <--> PC #2***

```bash
  -----------------------------------------------------------
  Server listening on 5201 (test #2)
  -----------------------------------------------------------
  Accepted connection from 192.168.1.239, port 58344
  [  5] local 192.168.1.125 port 5201 connected to 192.168.1.239 port 54893
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-3.01   sec  34.2 MBytes  95.1 Mbits/sec  0.184 ms  0/24553 (0%)
  [  5]   3.01-6.01   sec  34.1 MBytes  95.7 Mbits/sec  0.199 ms  0/24499 (0%)
  [  5]   6.01-9.01   sec  34.3 MBytes  95.7 Mbits/sec  0.201 ms  0/24609 (0%)
  [  5]   9.01-12.00  sec  34.1 MBytes  95.7 Mbits/sec  0.162 ms  0/24512 (0%)
  [  5]  12.00-15.00  sec  34.2 MBytes  95.7 Mbits/sec  0.244 ms  0/24552 (0%)
  [  5]  15.00-18.00  sec  34.2 MBytes  95.7 Mbits/sec  0.193 ms  0/24597 (0%)
  [  5]  18.00-21.01  sec  34.3 MBytes  95.7 Mbits/sec  0.214 ms  0/24638 (0%)
  [  5]  21.01-24.00  sec  34.1 MBytes  95.6 Mbits/sec  0.162 ms  22/24524 (0.09%)
  [  5]  24.00-27.01  sec  34.3 MBytes  95.7 Mbits/sec  0.219 ms  0/24625 (0%)
  [  5]  27.01-30.01  sec  34.2 MBytes  95.7 Mbits/sec  0.169 ms  0/24543 (0%)
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-30.01  sec   342 MBytes  95.6 Mbits/sec  0.169 ms  22/245652 (0.009%)  receiver
  
  C:\iperf>iperf3 -c 192.168.1.125 -i 3 -t 30
  Connecting to host 192.168.1.125, port 5201
  [  5] local 192.168.1.239 port 60038 connected to 192.168.1.125 port 5201
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-3.00   sec  35.9 MBytes   100 Mbits/sec
  [  5]   3.00-6.01   sec  34.1 MBytes  95.1 Mbits/sec
  [  5]   6.01-9.01   sec  33.8 MBytes  94.6 Mbits/sec
  [  5]   9.01-12.01  sec  34.1 MBytes  95.2 Mbits/sec
  [  5]  12.01-15.00  sec  33.8 MBytes  94.6 Mbits/sec
  [  5]  15.00-18.01  sec  34.1 MBytes  95.2 Mbits/sec
  [  5]  18.01-21.00  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  21.00-24.01  sec  34.0 MBytes  94.8 Mbits/sec
  [  5]  24.01-27.00  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  27.00-30.01  sec  34.0 MBytes  94.8 Mbits/sec
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-30.01  sec   342 MBytes  95.4 Mbits/sec                  sender
  [  5]   0.00-30.10  sec   340 MBytes  94.9 Mbits/sec                  receiver
  
  iperf Done.
```


* Iperf3: ***TCP: PC #2 <--> esp32 ksz8863 <--> PC #1***

```bash
  -----------------------------------------------------------
  Server listening on 5201 (test #3)
  -----------------------------------------------------------
  Accepted connection from 192.168.1.239, port 60037
  [  5] local 192.168.1.125 port 5201 connected to 192.168.1.239 port 60038
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-3.01   sec  34.0 MBytes  94.6 Mbits/sec
  [  5]   3.01-6.01   sec  33.9 MBytes  94.8 Mbits/sec
  [  5]   6.01-9.01   sec  34.0 MBytes  94.9 Mbits/sec
  [  5]   9.01-12.01  sec  34.0 MBytes  95.1 Mbits/sec
  [  5]  12.01-15.00  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  15.00-18.01  sec  34.0 MBytes  94.7 Mbits/sec
  [  5]  18.01-21.01  sec  34.0 MBytes  95.1 Mbits/sec
  [  5]  21.01-24.01  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  24.01-27.01  sec  34.0 MBytes  94.8 Mbits/sec
  [  5]  27.01-30.01  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  30.01-30.10  sec  1.00 MBytes  90.0 Mbits/sec
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-30.10  sec   340 MBytes  94.9 Mbits/sec                  receiver
  -----------------------------------------------------------
  Server listening on 5201 (test #4)
  -----------------------------------------------------------
  iperf3: interrupt - the server has terminated by signal Interrupt(2)
  
  C:\iperf>iperf3 -c 192.168.1.125 -i 3 -t 30
  Connecting to host 192.168.1.125, port 5201
  [  5] local 192.168.1.239 port 60038 connected to 192.168.1.125 port 5201
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-3.00   sec  35.9 MBytes   100 Mbits/sec
  [  5]   3.00-6.01   sec  34.1 MBytes  95.1 Mbits/sec
  [  5]   6.01-9.01   sec  33.8 MBytes  94.6 Mbits/sec
  [  5]   9.01-12.01  sec  34.1 MBytes  95.2 Mbits/sec
  [  5]  12.01-15.00  sec  33.8 MBytes  94.6 Mbits/sec
  [  5]  15.00-18.01  sec  34.1 MBytes  95.2 Mbits/sec
  [  5]  18.01-21.00  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  21.00-24.01  sec  34.0 MBytes  94.8 Mbits/sec
  [  5]  24.01-27.00  sec  33.9 MBytes  95.0 Mbits/sec
  [  5]  27.00-30.01  sec  34.0 MBytes  94.8 Mbits/sec
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate
  [  5]   0.00-30.01  sec   342 MBytes  95.4 Mbits/sec                  sender
  [  5]   0.00-30.10  sec   340 MBytes  94.9 Mbits/sec                  receiver
  
  iperf Done.
```

* Iperf3: ***UDP: PC #2 <--> esp32 ksz8863 <--> PC #1***

```bash
  C:\iperf>iperf3 -s -i 3
  -----------------------------------------------------------
  Server listening on 5201 (test #1)
  -----------------------------------------------------------
  Accepted connection from 192.168.1.125, port 57273
  [  5] local 192.168.1.239 port 5201 connected to 192.168.1.125 port 51604
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-3.01   sec  34.1 MBytes  95.0 Mbits/sec  0.176 ms  0/24524 (0%)
  [  5]   3.01-6.01   sec  34.2 MBytes  95.7 Mbits/sec  0.187 ms  0/24574 (0%)
  [  5]   6.01-9.01   sec  34.2 MBytes  95.7 Mbits/sec  0.174 ms  0/24554 (0%)
  [  5]   9.01-12.01  sec  34.2 MBytes  95.7 Mbits/sec  0.205 ms  0/24595 (0%)
  [  5]  12.01-15.01  sec  34.2 MBytes  95.7 Mbits/sec  0.220 ms  0/24567 (0%)
  [  5]  15.01-18.00  sec  34.1 MBytes  95.7 Mbits/sec  0.184 ms  0/24483 (0%)
  [  5]  18.00-21.00  sec  34.2 MBytes  95.7 Mbits/sec  0.223 ms  0/24572 (0%)
  [  5]  21.00-24.01  sec  34.3 MBytes  95.7 Mbits/sec  0.193 ms  0/24629 (0%)
  [  5]  24.01-27.01  sec  34.2 MBytes  95.7 Mbits/sec  0.197 ms  0/24583 (0%)
  [  5]  27.01-30.01  sec  34.2 MBytes  95.6 Mbits/sec  0.209 ms  0/24583 (0%)
  [  5]  30.01-30.04  sec   267 KBytes  96.4 Mbits/sec  0.173 ms  0/187 (0%)
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-30.04  sec   342 MBytes  95.6 Mbits/sec  0.173 ms  0/245851 (0%)  receiver
  
  
  C:\iperf>iperf3 -u -c 192.168.1.239 -i 3 -t 30 -b 100M
  Connecting to host 192.168.1.239, port 5201
  [  5] local 192.168.1.125 port 51604 connected to 192.168.1.239 port 5201
  [ ID] Interval           Transfer     Bitrate         Total Datagrams
  [  5]   0.00-3.01   sec  34.3 MBytes  95.6 Mbits/sec  24614
  [  5]   3.01-6.01   sec  34.3 MBytes  95.7 Mbits/sec  24605
  [  5]   6.01-9.01   sec  34.2 MBytes  95.7 Mbits/sec  24574
  [  5]   9.01-12.01  sec  34.3 MBytes  95.7 Mbits/sec  24608
  [  5]  12.01-15.02  sec  34.2 MBytes  95.7 Mbits/sec  24576
  [  5]  15.02-18.00  sec  34.1 MBytes  95.7 Mbits/sec  24460
  [  5]  18.00-21.02  sec  34.4 MBytes  95.7 Mbits/sec  24692
  [  5]  21.02-24.01  sec  34.1 MBytes  95.7 Mbits/sec  24513
  [  5]  24.01-27.00  sec  34.2 MBytes  95.7 Mbits/sec  24539
  [  5]  27.00-30.02  sec  34.4 MBytes  95.7 Mbits/sec  24670
  - - - - - - - - - - - - - - - - - - - - - - - - -
  [ ID] Interval           Transfer     Bitrate         Jitter    Lost/Total Datagrams
  [  5]   0.00-30.02  sec   342 MBytes  95.7 Mbits/sec  0.000 ms  0/245851 (0%)  sender
  [  5]   0.00-30.04  sec   342 MBytes  95.6 Mbits/sec  0.173 ms  0/245851 (0%)  receiver
  
  iperf Done.
```

* ***Quite nice! huh?***

## Iperf2

* for your info, I have installed Iperf2.2.1. and this version doesn't seem compatible with Iperf in esp32 Ethernet example.

* please make sure that you have installed Iperf2 in PC #1 in the above network diagram.

* please make sure that both of them have got an IP respectively.

* ***TCP : SERVER: PC <--> CLIENT: Host Ethernet (PORT 3) via PORT #1 of esp32 ksz8863 ev kit***

```bash

  C:\iperf>iperf-2.2.1-win64.exe -s -i 3 -t 30
  ------------------------------------------------------------
  Server listening on TCP port 5001
  TCP window size: 64.0 KByte (default)
  ------------------------------------------------------------
  [  1] local 192.168.1.125 port 5001 connected with 192.168.1.141 port 54818
  [ ID] Interval       Transfer     Bandwidth
  [  1] 0.00-3.00 sec  11.8 MBytes  33.0 Mbits/sec
  [  1] 3.00-6.00 sec  11.9 MBytes  33.2 Mbits/sec
  [  1] 6.00-9.00 sec  10.9 MBytes  30.6 Mbits/sec
  [  1] 9.00-12.00 sec  12.3 MBytes  34.5 Mbits/sec
  [  1] 12.00-15.00 sec  11.6 MBytes  32.5 Mbits/sec
  [  1] 15.00-18.00 sec  11.6 MBytes  32.3 Mbits/sec
  [  1] 18.00-21.00 sec  12.3 MBytes  34.3 Mbits/sec
  [  1] 21.00-24.00 sec  11.5 MBytes  32.2 Mbits/sec
  [  1] 24.00-27.00 sec  12.4 MBytes  34.6 Mbits/sec
  [  1] 27.00-30.00 sec  11.6 MBytes  32.5 Mbits/sec
  [  1] 0.00-30.00 sec   118 MBytes  33.0 Mbits/sec
  
  
  iperf> iperf -c 192.168.1.125 -i 3 -t 30 -b 100
  I (4813980) IPERF: mode=tcp-client sip=localhost:5001, dip=192.168.1.125:5001, interval=3, time=30
  I (4813990) iperf: Successfully connected
  
  Interval       Bandwidth
  iperf>  0.0- 3.0 sec  31.50 Mbits/sec
   3.0- 6.0 sec  31.67 Mbits/sec
   6.0- 9.0 sec  29.12 Mbits/sec
   9.0-12.0 sec  32.92 Mbits/sec
  12.0-15.0 sec  30.96 Mbits/sec
  15.0-18.0 sec  30.83 Mbits/sec
  18.0-21.0 sec  32.79 Mbits/sec
  21.0-24.0 sec  30.67 Mbits/sec
  24.0-27.0 sec  33.00 Mbits/sec
  27.0-30.0 sec  30.96 Mbits/sec
   0.0-30.0 sec  31.44 Mbits/sec
  I (4843990) iperf: TCP Socket client is closed.
  I (4843990) iperf: iperf exit

```

* ***TCP : SERVER: Host Ethernet (PORT 3) via PORT #1 of esp32 ksz8863 ev kit <--> CLIENT: PC***

```bash
  iperf> iperf -s -i 3 -t 30
  I (4953260) IPERF: mode=tcp-server sip=localhost:5001, dip=0.0.0.0:5001, interval=3, time=30
  I (4953260) iperf: Socket created
  iperf> I (4954920) iperf: accept: 192.168.1.125,58510
  
  Interval       Bandwidth
   0.0- 3.0 sec  24.27 Mbits/sec
   3.0- 6.0 sec  21.33 Mbits/sec
   6.0- 9.0 sec  21.50 Mbits/sec
   9.0-12.0 sec  21.67 Mbits/sec
  12.0-15.0 sec  22.59 Mbits/sec
  15.0-18.0 sec  22.56 Mbits/sec
  18.0-21.0 sec  21.90 Mbits/sec
  21.0-24.0 sec  21.37 Mbits/sec
  24.0-27.0 sec  21.30 Mbits/sec
  27.0-30.0 sec  22.49 Mbits/sec
   0.0-30.0 sec  22.10 Mbits/sec
  I (4984920) iperf: TCP Socket server is closed.
  I (4984920) iperf: iperf exit
  
  C:\iperf>iperf-2.2.1-win64.exe -c 192.168.1.141 -i 3 -t 30 -w 20M
  ------------------------------------------------------------
  Client connecting to 192.168.1.141, TCP port 5001
  TCP window size: 20.0 MByte
  ------------------------------------------------------------
  [  1] local 192.168.1.125 port 58510 connected with 192.168.1.141 port 5001
  [ ID] Interval       Transfer     Bandwidth
  [  1] 0.00-3.00 sec  29.0 MBytes  81.1 Mbits/sec
  [  1] 3.00-6.00 sec  8.00 MBytes  22.4 Mbits/sec
  [  1] 6.00-9.00 sec  8.13 MBytes  22.7 Mbits/sec
  [  1] 9.00-12.00 sec  8.13 MBytes  22.7 Mbits/sec
  [  1] 12.00-15.00 sec  8.50 MBytes  23.8 Mbits/sec
  [  1] 15.00-18.00 sec  8.38 MBytes  23.4 Mbits/sec
  [  1] 18.00-21.00 sec  8.25 MBytes  23.1 Mbits/sec
  [  1] 21.00-24.00 sec  8.00 MBytes  22.4 Mbits/sec
  [  1] 24.00-27.00 sec  8.00 MBytes  22.4 Mbits/sec
  [  1] tcp write failed
  [  1] 27.00-30.00 sec  8.38 MBytes  23.4 Mbits/sec
  [  1] 0.00-30.00 sec   103 MBytes  28.7 Mbits/sec

```

* ***UDP : SERVER: Host Ethernet (PORT 3) via PORT #1 of esp32 ksz8863 ev kit <--> CLIENT: PC***

```bash
  iperf> iperf -u  -s -i 3 -t 30
  I (5119910) IPERF: mode=udp-server sip=localhost:5001, dip=0.0.0.0:5001, interval=3, time=30
  I (5119910) iperf: Socket created
  I (5119920) iperf: Socket bound, port 35091
  iperf> 
  Interval       Bandwidth
   0.0- 3.0 sec  65.03 Mbits/sec
   3.0- 6.0 sec  66.48 Mbits/sec
   6.0- 9.0 sec  66.56 Mbits/sec
   9.0-12.0 sec  66.02 Mbits/sec
  12.0-15.0 sec  66.25 Mbits/sec
  15.0-18.0 sec  65.40 Mbits/sec
  18.0-21.0 sec  66.56 Mbits/sec
  21.0-24.0 sec  66.49 Mbits/sec
  24.0-27.0 sec  66.52 Mbits/sec
  27.0-30.0 sec  66.45 Mbits/sec
   0.0-30.0 sec  66.17 Mbits/sec
  I (5152200) iperf: Udp socket server is closed.
  I (5152200) iperf: iperf exit
  
  
  C:\iperf>iperf-2.2.1-win64.exe -u -c 192.168.1.141 -i 3 -t 30 -b 90M
  ------------------------------------------------------------
  Client connecting to 192.168.1.141, UDP port 5001
  Sending 1470 byte datagrams, IPG target: 0.00 us (kalman adjust)
  UDP buffer size: 64.0 KByte (default)
  ------------------------------------------------------------
  [  1] local 192.168.1.125 port 55936 connected with 192.168.1.141 port 5001
  [ ID] Interval       Transfer     Bandwidth
  [  1] 0.00-3.00 sec  32.9 MBytes  92.1 Mbits/sec
  [  1] 3.00-6.00 sec  32.9 MBytes  91.9 Mbits/sec
  [  1] 6.00-9.00 sec  32.9 MBytes  91.9 Mbits/sec
  [  1] 9.00-12.00 sec  33.0 MBytes  92.1 Mbits/sec
  [  1] 12.00-15.00 sec  33.0 MBytes  92.2 Mbits/sec
  [  1] 15.00-18.00 sec  33.1 MBytes  92.6 Mbits/sec
  [  1] 18.00-21.00 sec  32.9 MBytes  92.0 Mbits/sec
  [  1] 21.00-24.00 sec  33.0 MBytes  92.2 Mbits/sec
  [  1] 24.00-27.00 sec  32.9 MBytes  91.9 Mbits/sec
  [  1] 27.00-30.00 sec  32.9 MBytes  91.9 Mbits/sec
  [  1] 0.00-30.00 sec   329 MBytes  92.1 Mbits/sec
  [  1] Sent 234920 datagrams
  [332] WARNING: did not receive ack of last datagram after 10 tries.
```

* ***UDP : SERVER: PC <--> CLIENT: Host Ethernet (PORT 3) via PORT #1 of esp32 ksz8863 ev kit***

```bash
  
  C:\iperf>iperf-2.2.1-win64.exe -u -s -i 3 -t 30 -b 90M
  ------------------------------------------------------------
  Server listening on UDP port 5001
  UDP buffer size: 64.0 KByte (default)
  ------------------------------------------------------------
  [  1] local 192.168.1.125 port 5001 connected with 192.168.1.141 port 52156
  [ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
  [  1] 0.00-3.00 sec  32.3 MBytes  90.4 Mbits/sec   0.133 ms 0/23072 (0%)
  [  1] 3.00-6.00 sec  32.4 MBytes  90.5 Mbits/sec   0.120 ms 1/23080 (0.0043%)
  [  1] 6.00-9.00 sec  32.3 MBytes  90.4 Mbits/sec   0.123 ms 1/23074 (0.0043%)
  [  1] 9.00-12.00 sec  32.4 MBytes  90.5 Mbits/sec   0.125 ms 1/23080 (0.0043%)
  [  1] 12.00-15.00 sec  32.3 MBytes  90.4 Mbits/sec   0.129 ms 0/23071 (0%)
  [  1] 15.00-18.00 sec  32.4 MBytes  90.5 Mbits/sec   0.129 ms 0/23079 (0%)
  [  1] 18.00-21.00 sec  32.4 MBytes  90.5 Mbits/sec   0.124 ms 0/23082 (0%)
  [  1] 21.00-24.00 sec  32.3 MBytes  90.5 Mbits/sec   0.124 ms 0/23075 (0%)
  [  1] 24.00-27.00 sec  32.3 MBytes  90.4 Mbits/sec   0.128 ms 0/23073 (0%)
  [  1] recvmsg failed: Connection timed out.
  [  1] 27.00-30.00 sec  32.4 MBytes  90.5 Mbits/sec   0.185 ms 0/23076 (0%)
  [  1] 0.00-31.52 sec   324 MBytes  86.1 Mbits/sec   0.130 ms 3/230762 (0.0013%)
  
  iperf> iperf -u -c 192.168.1.125 -i 3 -t 30 -b 90
  I (5220740) IPERF: mode=udp-client sip=localhost:5001, dip=192.168.1.125:5001, interval=3, time=30
  I (5220740) iperf: Socket created, sending to 2097260736:5001
  
  Interval       Bandwidth
   0.0- 3.0 sec  86.25 Mbits/sec
   3.0- 6.0 sec  86.26 Mbits/sec
   6.0- 9.0 sec  86.27 Mbits/sec
   9.0-12.0 sec  86.27 Mbits/sec
  12.0-15.0 sec  86.27 Mbits/sec
  15.0-18.0 sec  86.27 Mbits/sec
  18.0-21.0 sec  86.27 Mbits/sec
  21.0-24.0 sec  86.27 Mbits/sec
  24.0-27.0 sec  86.27 Mbits/sec
  27.0-30.0 sec  86.27 Mbits/sec
   0.0-30.0 sec  86.27 Mbits/sec
  I (5250760) iperf: UDP Socket client is closed
  I (5250760) iperf: iperf exit

```
## Support

For support, [**email me**](jnlee4838@gmail.com)

## Related

Here are some related projects

[**esp32 ksz8863 dual Ethernet development board**](https://github.com/jnlee4838/esp32-ksz8863-dual-Ethernet).

