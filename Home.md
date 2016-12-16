## Trex VM/Scapy server
* Install VM using this [manual](https://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)
* Configure VM:
    * Open VM Settings -> Network -> Advanced -> Port forwarding
    * Add VM port forwarding for ports: 4501(async), 4507(scapy-server)
* Update trex:
    * Start VM and connect via ssh: `ssh -p 3022 trex@127.0.0.1`  (password: trex)
    * Update TRex to the latest release
```
    cd /home/trex/
    wget --no-cache http://trex-tgn.cisco.com/trex/release/latest
    tar -xzvf latest
```
* Run TRex server: `(cd /home/trex/v2.* ; sudo ./t-rex-64 -i )`

## Scapy server
* Connect to trex VM via ssh: `ssh -p 3022 trex@127.0.0.1`
* Get latest version of a Scapy Service:
```
sudo yum install -y git
git clone --branch field_engine_support https://github.com/kisel/trex-core.git /home/trex/trex-core
```
* Run scapy server:
```
(cd /home/trex/trex-core/scripts/automation/trex_control_plane/stl/services/scapy_server && python scapy_zmq_server.py -v )
```

## Trex Stateless GUI
Download latest release from [https://github.com/kisel/trex-stateless-gui/releases](https://github.com/kisel/trex-stateless-gui/releases)

You can use Mac/Windows installer (dmg/exe files)

### Packet editor
You can find embedded packet editor in a build/edit stream dialogs
![packet editor standalone app screenshot](https://raw.githubusercontent.com/kisel/trex-packet-editor-gui/master/docs/trex-packet-editor-main-dlg.png)

### Appending new layer
You can select available(suggested) layers, or type any layer you want to produce a malformed structure.
Click on a append field and start typing - autocompletion will show all available variants without restrictions.
![append-new-layer](https://cloud.githubusercontent.com/assets/891863/20344639/2419dc76-ac26-11e6-90c1-0b0f8f90074f.png)

### Moving and deleting layers
Packet editor is flexible and uses [Scapy](https://github.com/secdev/scapy) to build packets. It allows to create malformed packets, and shows a warning(red label on a layer name).
You can move and remove any layer(except Ether) by the right-click on the layer title
![incorrect-layer-structure-and-menu](https://cloud.githubusercontent.com/assets/891863/20344994/bb302b5a-ac27-11e6-8f5d-9c93ef8d2b7e.png)

### Menu and Toolbar
You can use menu, hotkeys and the toolbar to use the following features:
- create a new packet
- create a new packet from the template
- undo & redo
- import a first packet of the PCAP file
- Export packet to PCAP file or save current packet model to a JSON file
![menu-and-toolpbar](https://cloud.githubusercontent.com/assets/891863/20345211/ac1e1658-ac28-11e6-8043-5d336ac48073.png)

Menu is not available in the embeded mode

### Payload generator
Payload generator can append Random or template bytes to any layer
You have following options:

![payload-generator-options](https://cloud.githubusercontent.com/assets/891863/20345593/7477127a-ac2a-11e6-985d-b394d407a705.png)

Use template-code and specify the target size of a payload of a whole packet you want. Template code is a hex string. Example: "DE AD BE EF F0 0D" (6 bytes will be repeated to fill the target size. all whitespaces are ignored).
![payload-generator-code](https://cloud.githubusercontent.com/assets/891863/20345405/945fbf0c-ac29-11e6-86c7-125906da90f1.png)

You can upload a binary file as a payload
![payload-generator-file](https://cloud.githubusercontent.com/assets/891863/20345525/1ce3bfa4-ac2a-11e6-9220-3eccc83a1010.png)

Use "random ascii/bytes" option to generate random payloads of printable characters or any bytes.
![payload-generator-bytes-packet-size](https://cloud.githubusercontent.com/assets/891863/20345481/f640c8ba-ac29-11e6-9b93-94f38fdfced2.png)

### Binary viewer
At any time you can see the binary representation of a network packet you've created.
Click on a field to highlight corresponding packet bytes in a binary viewer

![binary-viewer-mac](https://cloud.githubusercontent.com/assets/891863/20345848/97368920-ac2b-11e6-9cc2-dd43cbf525cb.png)

![binary-viewer-text-payload](https://cloud.githubusercontent.com/assets/891863/20345855/9f3d04be-ac2b-11e6-953e-68052ed6e44d.png)


### Field engine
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

## Import parameters from simple configuration mode:

It is easy to export parameters from simple configuration mode to Advanced(Packet Editor + Field Engine).

![screen shot 2016-12-16 at 12 36 44 pm](https://cloud.githubusercontent.com/assets/2825175/21252863/f5caead0-c38c-11e6-8c8a-9860ba7f372b.png)

![screen shot 2016-12-16 at 12 37 49 pm](https://cloud.githubusercontent.com/assets/2825175/21252864/f5ec5896-c38c-11e6-8c0b-074a9cfb78e6.png)

![screen shot 2016-12-16 at 12 38 03 pm](https://cloud.githubusercontent.com/assets/2825175/21252865/f60e6e72-c38c-11e6-9970-7810615a788e.png)

![screen shot 2016-12-16 at 12 38 23 pm](https://cloud.githubusercontent.com/assets/2825175/21252866/f60f62c8-c38c-11e6-865d-b576cca16efe.png)

