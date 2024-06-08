# *Testing the package*
The file [test.py] (https://github.com/ahmedqamesh/AnagateCAN/blob/master/test.py) includes some simple commands to test the package. Since the data to be read/written is 32 bits (4 bytes) or less, then it can be done in an expedited packet *expedited transfer* (all data is in a single CAN frame); thus only one transmit and one confirm receive is necessary. 

## *Expedited write dictionary object*

**Read request from the master (Hardware) to the node:** Using Expedited read dictionary object. This data list will be defined as 

<p align="center">
  <img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/ReadSDO.png" width="500" title="">
</p>

**Response message from the node:** looks as below

<p align="center">
  <img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/sdomessageResponse.png" width="700" title="">
</p>

- *COB-ID* = 588 reflects the use of an *SDO Response* (COB-ID = 580 + 8).
- *CCS* (client command specifier) is the transfer type (e.g. 1: Download, 2: Upload)
- *t* is a toggle bit (unused)
- *n* is the number of bytes in data bytes 4-7 that do not contain data (valid if e & s are set)
- If set, *e* indicates an “expedited transfer” (all data is in a single CAN frame)
- If set, *s* indicates that data size is shown in n
- *Index* (16 bits) and *subindex* (8 bits) reflect the OD address to be accessed
  - [e.g. if the index sent is *0x2200* and subindex is *1* the *Index* (16 bits) = 000000 00100010  and *subindex* (8 bits) = 0001]
- Finally, bytes 4-7 contains the data itself.


**Example(1):** To request the Monitoring values of our Hardware (PSPP 0) [*index = 0x2200+0, subindex = 1*]
the command will be as follow

```diff
# SDO_TX = 0x600
# NodeId = 8 (The *FPGA NodeId* in our Test ;))
! cmd = 0x40
- id = 0x2200 (an index message based on our manual: it will give Byte1 and Byte2)
+ subindex = 1
```

The function getMessage() in [channel.py](https://github.com/ahmedqamesh/AnagateCAN/blob/master/analib/channel.py) gets the response from the accessed node by returning CobId, data, and datalength (DLC).

Running the function write with an index 0x2200 and a subindex is 1 will return the following Response message
```diff
ID: 588
Data: 43 00 22 01 000000c0
DLC: 8
```
The same output can be seen by connecting any Kvaser device (e.g [Kvaser Leaf Light v2](https://www.kvaser.com/software/7330130980146/V1_2_189/kvaser_leaf_light_v2_usersguide.pdf)) then run [Kvaser's CanKing](https://www.kvaser.com/canking/) for CAN bus monitoring.

Example(2): To request the Monitoring values of our Hardware, for several indices [index = 0x2200+i, subindex = 1] where i is the number of available PSPPs. For this purpose, the file [test_SDO.py](https://github.com/ahmedqamesh/AnagateCAN/blob/master/test_SDO.py) is created, where a special class called sdoReadCAN is made for this!. The function sdoRead will print the same output in Example(1) for 4 PSPPs, interpreted as Voltage, Temperature 1, Temperature 2. With the vendor ID of our device using [index = 0x1000, subindex = 1]. The output is as follows

<p align="center">
  <img src="https://github.com/ahmedqamesh/AnagateCAN/blob/master/images/sdoCANInterpreted.png" width="500" title="">
</p>


