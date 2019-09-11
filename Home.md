- [Trex stateless GUI feature overview](https://github.com/cisco-system-traffic-generator/trex-stateless-gui/blob/master/README.md)
- [Trex server](#trex-server)
- [Trex Stateless GUI](#trex-stateless-gui)
  * [Installation](#installation)
    + [JRE installation](#jre-installation)
  * [Dashboard](#dashboard)
    + [Global statistics](#global-statistics)
    + [Ports statistics table](#ports-statistics-table)
    + [Ports filter](#ports-filter)
    + [Streams statistics table](#streams-statistics-table)
    + [Streams count filter](#streams-count-filter)
    + [Latency window table](#latency-window-table)
    + [Latency histogram table](#latency-histogram-table)
    + [Charts](#charts)
    + [Clear](#clear)
  * [Port management](#port-management)
    + [Port attributes](#port-attributes)
    + [Layer mode configuration](#layer-mode-configuration)
    + [Hardware counters](#hardware-counters)
  * [Packet Capture](#packet-capture)
    + [Monitor](#monitor)
    + [Record](#record)
  * [Packet editor](#packet-editor)
    + [Appending new layer](#appending-new-layer)
    + [Moving and deleting layers](#moving-and-deleting-layers)
    + [Menu and Toolbar](#menu-and-toolbar)
    + [Payload generator](#payload-generator)
    + [Binary viewer](#binary-viewer)
    + [Field engine](#field-engine)
    + [Automatically import parameters from simple configuration mode](#automatically-import-parameters-from-simple-configuration-mode)
  * [TRex Daemon](#trex-daemon)
    + [Config editor](#config-editor)
    + [Start and Stop TRex](#start-and-stop-trex)
- [Build a Native App](#build-a-native-app)
- [Building a Windows Installer and Native Application EXE](#building-a-windows-installer-and-native-application-exe)
  * [Build an EXE Installer with Inno Setup](#build-an-exe-installer-with-inno-setup)
  * [Build an MSI with WiX](#build-an-msi-with-wix)

## Trex server
The fastest and easiest way to configure TRex is install it locally into VirtualBox. Here is a step by step installation instruction:
* Install VM using this [manual](https://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)
* Configure VM:
    * Open VM Settings -> Network -> Advanced -> Port forwarding
    * Add VM port forwarding for ports: 4501(async), 4507(scapy-server)
* Update trex:
    * Start VM and connect via ssh: `ssh -p 3022 trex@127.0.0.1`  (password: trex)
    * Update TRex to the latest release
```
    cd /opt/trex/
    wget --no-cache http://trex-tgn.cisco.com/trex/release/latest
    tar -xzvf latest
```
* Run TRex server: `(cd /opt/trex/v2.* ; sudo ./t-rex-64 -i )`

## Trex Stateless GUI
Download latest release from [https://github.com/cisco-system-traffic-generator/trex-stateless-gui/releases](https://github.com/cisco-system-traffic-generator/trex-stateless-gui/releases)

You can use Mac/Windows installer (dmg/exe files)

### Installation

To run TRex stateless GUI you should have Java Runtime 8 installed.

#### JRE installation

To start TRex stateless GUI you should install Oracle JRE 8 (1.8). Please, follow this [link](https://java.com/ru/download/).

### Dashboard

Dashboard is active only if the TRex Stateless GUI connected to the TRex server.
You can open it from the Stats menu or by click on the dashboard icon in top-right corner of the main window.

![trex-main-open-dashboard](https://cloud.githubusercontent.com/assets/11919839/25692272/6ae89ba4-30cb-11e7-80f5-c732f06054de.png)

#### Global statistics

At the top of the dashboard you can see global TRex statistics.
Global statistics contains ten panels which represents main TRex statistics.
Four of them have an color indicator which is green if value is good and red if it is not.
It are "CPU", "Rx CPU", "Drop Rate" and "Queue Full".
For the "CPU" and "Rx CPU" a good value threshold is 85%, for the "Drop Rate" and "Queue Full" it is 0.

#### Ports statistics table

Ports statistics table represents total information about all selected ports and detail information about each of it.
Here is two rows which have color indicator with good value threshold equals to 0.
It are oerrors and ierrors.

![trex-dashboard-ports](https://cloud.githubusercontent.com/assets/11919839/25692266/6ac74b20-30cb-11e7-8bc2-f20f7ef08084.png)

#### Ports filter

On the left side of the dashboard you can see the filter panel.

You can filter statistics by selection the port owner(All, My).

![trex-dashboard-ports-owner-my](https://cloud.githubusercontent.com/assets/11919839/25692271/6acd4368-30cb-11e7-82ab-43c6b7b8e71f.png)

Or you can select specific ports.

![trex-dashboard-ports-selection](https://cloud.githubusercontent.com/assets/11919839/25692269/6aca8a10-30cb-11e7-8110-ca52950caf8d.png)

#### Streams statistics table

Streams statistics table represents detail information about active streams.

![trex-dashboard-streams](https://cloud.githubusercontent.com/assets/11919839/25692267/6ac899e4-30cb-11e7-8a58-ff7740b4caa0.png)

#### Streams count filter

At the bottom of the filter panel you can specify count of streams which you want to see.
 
![trex-dashboard-streams-count](https://cloud.githubusercontent.com/assets/11919839/25692270/6acbfa26-30cb-11e7-9573-39cf15ee256b.png)

#### Latency window table

Latency window table represents detail information about the last ten temporary max latencies, jitter, max latency, avg latency and common information about the errors.
Errors row has color indicator with good value threshold equals to 0.
 
![trex-dashboard-latency-window](https://cloud.githubusercontent.com/assets/11919839/25692268/6ac8822e-30cb-11e7-969d-542939525020.png)

#### Latency histogram table

Latency window table represents detail information about the latencies and errors.
All error rows have color indicator with good value threshold equals to 0.

![trex-dashboard-latency-histogram](https://cloud.githubusercontent.com/assets/11919839/25692262/6aa357b0-30cb-11e7-91d4-f0d73999371b.png)

#### Charts

Charts view represents graphical information about the streams and latencies.

![trex-dashboard-charts](https://cloud.githubusercontent.com/assets/11919839/25692264/6aa6983a-30cb-11e7-9d27-4729ac1dcfa5.png)

You need to enable RX stats for Streams in order to see them on charts:
![enable rx stats for stream](https://user-images.githubusercontent.com/891863/36307019-c3db7844-134c-11e8-91d4-c181bcee4a21.png)


You can choose charts interval.

![trex-dashboard-charts-interval](https://cloud.githubusercontent.com/assets/11919839/25692260/6aa2bf12-30cb-11e7-8543-a6765843f10f.png)

You can choose layout to see more charts at the same time.

![trex-dashboard-charts-layout](https://cloud.githubusercontent.com/assets/11919839/25692261/6aa2ffb8-30cb-11e7-83d3-4ebd1398792e.png)

You can click on the chart to select it type.

![trex-dashboard-charts-selector](https://cloud.githubusercontent.com/assets/11919839/25692263/6aa3bbb0-30cb-11e7-8f9f-68c92354aa04.png)

#### Clear

Clear button provides ability to reset statistics.

![trex-dashboard-clear](https://cloud.githubusercontent.com/assets/11919839/25692265/6aa86ed0-30cb-11e7-8d9a-df7ad9eef136.png)


### Port management
#### Port attributes
Port attributes tab displays detailed port information and provides capabilities to modify port attributes such as Multicast, Promiscuous, Flow control and others. Also it is possible to control port's service mode right from the GUI.

![Port Attributes](https://cloud.githubusercontent.com/assets/2825175/25737935/93aaad6e-31a4-11e7-8d27-b51b3dd3d8c2.png)

#### Layer mode configuration
Now you can easily configure port in L2 or L3 mode with automatic ARP resolution. Also you can ping hosts with properly configured L3 mode. IPv6 is supported also. You can discover IPv6 neighbors and use theirs MAC in L2 configuration. Pinging IPv6 hosts works also.

![Port Layer Configuration](https://user-images.githubusercontent.com/2825175/29268895-21876212-8119-11e7-95dd-654e35555165.png)

#### Hardware counters
If you have real NIC you probably need to see hardware counters for debugging purposes or any other matters. By default non-zero counters is visible. If you need to find certain counter you can specify it's name in the filter and pin interested one and see the value despite on filter options.

![Port Hardware Counters](https://cloud.githubusercontent.com/assets/2825175/25737936/93abb1fa-31a4-11e7-80d9-601c114a6307.png)

### Packet Capture
User can monitor activity on TRex ports without connecting to the TRex console. It is very useful capability which completes full lifecycle of traffic generation. Create streams -> Combine them into a profile and specify bandwidth/rate etc -> Start Traffic -> Verify the results.

#### Monitor
The are two ways to see captured packets in realtime. The first one is use simple TRex GUI. And the second one is launch monitoring in Wireshark.

![capture_monitor_compressed](https://user-images.githubusercontent.com/2825175/29270537-853ddda6-8121-11e7-9948-80da7e5f47df.gif)

Similar to Wireshark TRex GUI also can show detailed packet information.

![packet_viewer](https://user-images.githubusercontent.com/2825175/29270574-b3c6023e-8121-11e7-86e2-c2bda876ba8e.png)

#### Record

Another useful feature is record packets and save them as PCAP file later.

![capture_recorder_compressed](https://user-images.githubusercontent.com/2825175/29270634-f794f7ea-8121-11e7-94a1-5f461a6ecb3e.gif)


### Packet editor
You can find embedded packet editor in a build/edit stream dialogs. To open Packet Editor you need to click on "Advanced mode" button in stream editor window.

![packet editor standalone app screenshot](https://raw.githubusercontent.com/kisel/trex-packet-editor-gui/master/docs/trex-packet-editor-main-dlg.png)

#### Appending new layer
You can select available(suggested) layers, or type any layer you want to produce a malformed structure.
Click on a append field and start typing - autocompletion will show all available variants without restrictions.
![append-new-layer](https://cloud.githubusercontent.com/assets/891863/20344639/2419dc76-ac26-11e6-90c1-0b0f8f90074f.png)

#### Moving and deleting layers
Packet editor is flexible and uses [Scapy](https://github.com/secdev/scapy) to build packets. It allows to create malformed packets, and shows a warning(red label on a layer name).
You can move and remove any layer(except Ether) by the right-click on the layer title
![incorrect-layer-structure-and-menu](https://cloud.githubusercontent.com/assets/891863/20344994/bb302b5a-ac27-11e6-8f5d-9c93ef8d2b7e.png)

#### Menu and Toolbar
You can use menu, hotkeys and the toolbar to use the following features:
- create a new packet
- create a new packet from the template
- undo & redo
- import a first packet of the PCAP file
- Export packet to PCAP file or save current packet model to a JSON file
![menu-and-toolpbar](https://cloud.githubusercontent.com/assets/891863/20345211/ac1e1658-ac28-11e6-8043-5d336ac48073.png)

Menu is not available in the embeded mode

#### Payload generator
Payload generator can append Random or template bytes to any layer
You have following options:

![payload-generator-options](https://cloud.githubusercontent.com/assets/891863/20345593/7477127a-ac2a-11e6-985d-b394d407a705.png)

Use template-code and specify the target size of a payload of a whole packet you want. Template code is a hex string. Example: "DE AD BE EF F0 0D" (6 bytes will be repeated to fill the target size. all whitespaces are ignored).
![payload-generator-code](https://cloud.githubusercontent.com/assets/891863/20345405/945fbf0c-ac29-11e6-86c7-125906da90f1.png)

You can upload a binary file as a payload
![payload-generator-file](https://cloud.githubusercontent.com/assets/891863/20345525/1ce3bfa4-ac2a-11e6-9220-3eccc83a1010.png)

Use "random ascii/bytes" option to generate random payloads of printable characters or any bytes.
![payload-generator-bytes-packet-size](https://cloud.githubusercontent.com/assets/891863/20345481/f640c8ba-ac29-11e6-9b93-94f38fdfced2.png)

#### Binary viewer
At any time you can see the binary representation of a network packet you've created.
Click on a field to highlight corresponding packet bytes in a binary viewer

![binary-viewer-mac](https://cloud.githubusercontent.com/assets/891863/20345848/97368920-ac2b-11e6-9cc2-dd43cbf525cb.png)

![binary-viewer-text-payload](https://cloud.githubusercontent.com/assets/891863/20345855/9f3d04be-ac2b-11e6-953e-68052ed6e44d.png)


#### Field engine
![field-editor](https://cloud.githubusercontent.com/assets/2825175/20781437/3d077488-b7b5-11e6-8012-8001fffc1517.png)

List of supported instructions
* STLVmFlowVar
* STLVmWrFlowVar
* STLVmWrMaskFlowVar
* STLVmFixIpv4
* STLVmTrimPktSize
* STLVmTupleGen
* STLVmFlowVarRepetableRandom
* STLVmFixChecksumHw

Smart autocomplete for instruction parameters. Flow variable names:

<img width="428" alt="field-editor-autocomplete-var_names" src="https://cloud.githubusercontent.com/assets/2825175/20897004/d62a2ea8-bb52-11e6-947e-850616ed11c0.png">

Fields' offset names:

![field-editor-autocomplete-offsets](https://cloud.githubusercontent.com/assets/2825175/20781569/6e4cc4de-b7b6-11e6-9ef3-d10b25f8855f.png)

Handle protocol duplication. Packet structure widget and offset autocompleter knows when packet contains duplicate protocols and suggest protocol indexes also.

<img width="428" alt="field-editor-autocomplete-offsets-with-duplicate-IP" src="https://cloud.githubusercontent.com/assets/2825175/20897215/ee353b90-bb53-11e6-8ee5-d3cf3d03c2ad.png">

Create predefined instructions template with initial parameter values:

<img width="756" alt="screen shot 2016-12-06 at 1 43 33 am" src="https://cloud.githubusercontent.com/assets/2825175/20897635/b677b30c-bb55-11e6-994c-f418ad9f00fc.png">

<img width="264" alt="screen shot 2016-12-06 at 1 45 26 am" src="https://cloud.githubusercontent.com/assets/2825175/20897636/b69ef016-bb55-11e6-8d7e-0e68c3c22311.png">

Interactive help for instructions:

![field-editor-help](https://cloud.githubusercontent.com/assets/2825175/20781720/abf88a1a-b7b7-11e6-8dd1-93d64a179c69.png)

#### Automatically import parameters from simple configuration mode

It is easy to export parameters from simple configuration mode to Advanced(Packet Editor + Field Engine).

![screen shot 2016-12-16 at 12 36 44 pm](https://cloud.githubusercontent.com/assets/2825175/21252863/f5caead0-c38c-11e6-8c8a-9860ba7f372b.png)

![screen shot 2016-12-16 at 12 37 49 pm](https://cloud.githubusercontent.com/assets/2825175/21252864/f5ec5896-c38c-11e6-8c0b-074a9cfb78e6.png)

![screen shot 2016-12-16 at 12 38 03 pm](https://cloud.githubusercontent.com/assets/2825175/21252865/f60e6e72-c38c-11e6-9970-7810615a788e.png)

![screen shot 2016-12-16 at 12 38 23 pm](https://cloud.githubusercontent.com/assets/2825175/21252866/f60f62c8-c38c-11e6-865d-b576cca16efe.png)

### TRex Daemon

You can find TRex Daemon dialog in menu bar. It provides ability to edit config, start and stop remote TRex, if daemon is started on TRex machine.

#### Config editor 

![TRex daemon config editor](https://user-images.githubusercontent.com/35273613/50143668-d2da5f80-02df-11e9-86f6-209d6897cffa.png)

Based on TRex config parameters, provides convenient interface for editing TRex config. Button `Load default config` pulls default config from TRex remote machine and uploads it to the GUI.

#### Start and stop TRex

![Started TRex](https://user-images.githubusercontent.com/35273613/50143880-4e3c1100-02e0-11e9-9c83-c2980f045395.png)

After you've configured TRex with needed parameters, you could start it using the daemon. Previewed YAML will be uploaded to TRex machine and will be used to start TRex.

## Build a Native App

This section describes how to build a native application bundle (EXE for Windows and DMG for Mac).

1. `mvn clean jfx:native` (generates the native packaging using Maven).
2. Look for the the installer, DMG, or EXE in `(project)\target\jfx\native`.

This will build an installer for whatever platform you are building on. Building on a Mac will produce a Mac app. Building on a Windows PC will produce a Windows app.

## Building a Windows Installer and Native Application EXE

Building a Mac DMG or Windows EXE works straight of the box. However, Windows requires either WiX for MSI creation or Inno Setup for an EXE-based installer (both install an EXE for the JavaFX application along with a packaged JRE).

Both don't need to be installed, just whichever one gets you to your desired installer format.

### Build an EXE Installer with Inno Setup

Follow the steps below to create an EXE-based installer with Inno Setup and the JavaFX Maven plugin.

1. Download from [Inno Setup's site](http://www.jrsoftware.org/isinfo.php)
2. Install it (I defaulted most of the installation options)
3. Add `C:\Program Files (x86)\Inno Setup 5` to your system `Path` variable.

Once done, run `mvn jfx:native` to create an EXE based installer at `(project)\target\jfx\native`.

By running the EXE installer, it installs the JavaFX application to the user's local app data folder, as well as an uninstaller entry in the `Programs and Features` control panel. The application is also launched immediately following installation.

### Build an MSI with WiX

To install WiX and have the JavaFX Maven plugin use it during a build, do the following:

1. Download from [WiX's site](http://wixtoolset.org/)
2. Install it.
3. Add `C:\Program Files (x86)\WiX Toolset v3.10\bin` to your system `Path` variable.

Once that is complete, `mvn jfx:native` will create an MSI file in `(project)\target\jfx\native\bundles`.

Running the MSI installs the application to `C:\Program Files (x86)\(project name)` without prompt. Additionally, it creates an uninstaller listing in the `Programs and Features` control panel.
