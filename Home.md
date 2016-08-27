# eMMC Partition Read Utility

An eMMC is a large capacity flash storage device. Since it is so large, the device is typically divided up into partitions.  The first segment of the device describes those partitions

* Partition descriptor size: 8192 bytes (2000h)  
* First partition entry offset: 1024 (400h)
* Each partition entry: 256 bytes (100h)
* Each partition begin/end block is expressed in 512 byte (200h) blocks.


