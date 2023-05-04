# Original R4 & M3 DS Simply

This page documents the extra card commands supported by the original R4, as well as the 1:1 clone, M3 DS Simply (herein OG R4). This page was written in collaboration between [Gericom](https://github.com/Gericom) (Section I) and [lifehackerhansol](https://github.com/lifehackerhansol) (Section II).

## Section I - Commands and hardware behaviour

Note that the OG R4 only supported non-HC SD cards. As such the commands can only address up to 4GB on a SD card. 

All extra card commands for the R4 are for game mode and use the scrambler for both command and data as is usual for game mode commands. Write data (not command) send from the DS to the card appears never to be scrambled by the DS card hardware, although the scrambler state itself does advance.

It appears that all R4 commands use 0 cycles of initial latency (L1) and 24 cycles of page latency (L2), with the 6.7 MHz clock. 

Card ID commands are not patched and use the timings from the retail game ROM header, but without L1 latency (that's what the SDK does). Those can be as fast as a single cycle of L2 latency, depending on the game. 

Failing to respond to card ID reads will trigger a card pull-out response in retail games. The card ID should never be adapted to the retail game being played and should stay equal to the one that the console received the very first time at boot in normal mode. The actual value of the card ID does not seem to matter much, as long as bit 31 reflects the protocol version that should be used.


Below are a list of commands in u64. From left to right is `REG_CARD_COMMAND[0]` to `REG_CARD_COMMAND[7]` as defined in libnds.

* `0000000000000000` 
    - No idea what it does, sending back `0x00000000` works.
* `B000000000000000`
    - Get card info. Normally returns `0x000001F4`.
    * The DLDI driver checks for `returnValue & 7 == 4` in the `isInserted` function.
* `B2XXXXXXXX000000` 
    - Start save read at address `0xXXXXXXXX`.
    * Address should most likely be 512 byte aligned. Returns `0x00000001` while the card is busy performing the read and `0x00000000` once the data is available. This command is polled as long as the return value is 1.
* `B3XXXXXXXX000000` 
    - Get save data at address `0xXXXXXXXX` that was previously requested by command `B2`.
    * Not sure if the address is actually used by the card or can be any dummy value. Returns the 512 byte block of save data.
* `B4XXXXXXXX000000` 
    - Sets the address (`0xXXXXXXXX`) of the FAT entry for ROM (lsb of address is 0) or save (lsb of address is 1).
    * This is a 2-byte aligned SD address. Returns `0x00000001` while the card is busy initializing the cluster map and `0x00000000` once ready. This command is polled as long as the return value is 1.
* `B6XXXXXXXX000000` 
    - Start ROM read at address `0xXXXXXXXX`.
    * Address should be 512 byte aligned. Returns `0x00000001` while the card is busy performing the read and `0x00000000` once the data is available. This command is polled as long as the return value is 1. The data can then be read with the standard `B7` command.
* `B9XXXXXXXX000000` 
    - Start SD read at address `0xXXXXXXXX`.
    * Address is in bytes, but should be 512 byte aligned. Returns `0x00000001` while the card is busy performing the read and `0x00000000` once the data is available. This command is polled as long as the return value is 1.
* `BAXXXXXXXX000000` 
    - Get SD data at address `0xXXXXXXXX` that was previously requested by command `B9`.
    * Not sure if the address is actually used by the card or can be any dummy value. Returns the 512 byte block of SD data.
* `BBXXXXXXXX000000` 
    - Start SD write to address `0xXXXXXXXX`.
    * Address is in bytes, but should be 512 byte aligned. The command expects 512 bytes of data that will be written to the SD card.
* `BCXXXXXXXX000000` 
    - Get SD write status.
    * Not sure if the address is actually used by the card or can be any dummy value. Returns `0x00000001` while the card is busy performing the write and `0x00000000` once done. This command is polled as long as the return value is 1.
* `BDXXXXXXXX000000` 
    - Start save write to address `0xXXXXXXXX`.
    * Address should most likely be 512 byte aligned. The command expects 512 bytes of data that will be written to the save.
* `BEXXXXXXXX000000` 
    - Get save write status.
    * Not sure if the address is actually used by the card or can be any dummy value. Returns `0x00000001` while the card is busy performing the write and `0x00000000` once done. This command is polled as long as the return value is 1.

When initializing the R4 for retail ROM use it seems there are some `0000000000000000` dummy commands send. Not sure if that is actually needed to make it work. 

After that `B4` is used to initialize the cluster map for ROM and save file. The save file should have already been created on the SD card by the software on the DS side. The retail game is patched by the DS side software to perform ROM reads using the requesting mechanism (`B6`/`B7`) and to perform save reads and writes using the corresponding card commands (`B2`/`B3` and `BD`/`BE`) instead of SPI. 

The advantage of the requesting/feedback mechanism for ROM reads is that the data can be read as soon as it is ready. SD cards can have varying read latency and without a feedback mechanism you'd always have to account for the worst case, which can be more than the maximum amount of latency that can be specified in the IO registers and would be awful for the performance.


## Section II - Basic FAT pseudocode(?)
Below describe basic SD card read/write routines, just enough to get a FAT file system up and running. 

The card commands will be explained in u64 hex, as follows:

`XXXXXXXX XXXXXXXX`

Each two digits, from left to right, is `REG_CARD_COMMAND[0]` to `REG_CARD_COMMAND[7]` as defined in libnds.    
Lowercase `x` will imply that this is unused. Any others are explained.

Here, we also use `cardPolledTransfer` from libnds. See here for reference: https://github.com/devkitPro/libnds/blob/master/source/common/card.c

### Read

Reading from the SD only works in 0x200 byte chunks (128 u32s). There is no batch RW: you only read/write one 0x200 byte chunk at a time.

Sector addresses must be `<< 9`.

#### Reading 1 sector:
```
CARD_COMMAND = B9aaaaaa aaxxxxxx
aaaaaaaa = u32 sector (highest bit to lowest bit)
REG_ROMCTRL = 0xa7586000;
loop command until REG_CARD_DATA_RD == 0
// zero means read is ready to start

CARD_COMMAND = BAaaaaaa aaxxxxxx
aaaaaaaa = u32 sector (highest bit to lowest bit) // it is unknown whether this is needed
REG_ROMCTRL = 0xa1586000;
cardPolledTransfer to your buffer of size 0x200 bytes (128 u32s).
```
To read more than 0x200 bytes, simply loop the above.

NOTE: devkitPro's `cardPolledTransfer` does not support unaligned buffers. Write a version of `cardPolledTransfer` yourself that handles it.

### Write

Writing has the exact same restriction as read.

#### Writing 1 sector:
```
CARD_COMMAND = BBaaaaaa aaxxxxxx
aaaaaaaa = u32 sector (highest bit to lowest bit)

REG_ROMCTRL = 0xe1586000;
// from here, we need a reverse of cardPolledTransfer that will write u32 chunks to REG_CARD_DATA_RD
// make sure it handles unaligned buffers!
// loop until 0x200 bytes (128 u32s) are written

// instruct cart that data end
CARD_COMMAND = BCaaaaaa aaxxxxxx
aaaaaaaa = u32 sector (highest bit to lowest bit) // it is unknown whether this is needed
REG_ROMCTRL = 0xa7586000
loop command until REG_CARD_DATA_RD == 0
// zero means card is now idle
```
To write more than 0x200 bytes, simply loop the above.

### Others

There is no particular init code. It is all handled by the R4 firmware. In DLDI, initialization can happen in `startup()` and `isInserted()`. You can opt out of implementing this and simply return true on both startup() and isInserted(); this does not affect operations.

There is a way to validate whether it is an actual OG R4 (or at least, that is the intention):
```
CARD_COMMAND: B0xxxxxx xxxxxxxx
REG_ROMCTRL = 0xa7586000

If REG_CARD_DATA_RD & 0x7 == 0x4, this is an OG R4. Or so we hope.
```


### Bonus: Ace3DS+! (R4iLS, EX4DS)

As far as Section II is concerned (Section I is not entirely accurate for the Ace3DS+), the only thing different about the Ace3DS+ are three things:
- 0xB0 seems to do nothing
- Sector addresses are not <<9'd
- When using 0xBC, `REG_CARD_COMMAND[7]` is also an XOR of 0xBC and `REG_CARD_COMMAND[1]` to `REG_CARD_COMMAND[4]` that was used in the previous 0xBB command

