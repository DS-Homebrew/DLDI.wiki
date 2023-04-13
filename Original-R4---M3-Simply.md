This page documents the card commands used in the original R4, as well as the 1:1 clone, M3 DS Simply (herein OG R4.)

The card commands will be explained in u64 hex, as follows:

`XXXXXXXX XXXXXXXX`

Each two digits, from left to right, is `REG_CARD_COMMAND[0]` to `REG_CARD_COMMAND[7]`.    
Lowercase `x` will imply that this is unused. Any others are explained.

Here, we also use `cardPolledTransfer` from libnds. See here for reference: https://github.com/devkitPro/libnds/blob/master/source/common/card.c

## Init

DLDI function: `startup()`/`isInserted()`

There is no particular init code. It is all handled by the R4 firmware. But there is a way to validate whether it is an actual OG R4:
```
CARD_COMMAND: B0xxxxxx xxxxxxxx
REG_ROMCTRL = 0xa7586000

If REG_CARD_DATA_RD & 0x7 == 0x4, this is an OG R4. 
```

You can opt out of implementing this and simply return true on both startup() and isInserted(); this does not affect operations.

## Read
DLDI function: `readSectors(u32 sector, u32 numSectors, void* buffer)`

Reading from the SD only works in 0x200 byte chunks (128 u32s). There is no batch RW: you only read/write one 0x200 byte chunk at a time.

Sector addresses must be `<< 9` (this seems to be a characteristic of non-SDHC drivers).

It's entirely possible that SDHC also works by simply not doing `<< 9`, but since the read-only firmware only supports non-SDHC, we have no way to validate this as we can't boot from an SDHC device.

### Reading 1 sector:
```
CARD_COMMAND = B9aaaaaa aaxxxxxx
aaaaaaaa = u32 sector

REG_ROMCTRL = 0xa7586000;
read REG_CARD_DATA_RD once, the output isn't important but we need to flush it before doing anything else
// note, devkitPro's cardPolledTransfer supports NULL destination, you can use that

CARD_COMMAND = BAxxxxxx xxxxxxxx
REG_ROMCTRL = 0xa1586000;
cardPolledTransfer to your buffer of size 0x200 bytes (128 u32s).
```
To read more than 0x200 bytes, simply loop the above.

NOTE: devkitPro's cardPolledTransfer does not support unaligned buffers. Write a version of cardPolledTransfer yourself that handles it.

## Write
DLDI function: `writeSectors(u32 sector, u32 numSectors, void* buffer)`

Writing has the exact same restriction as read.

### Writing 1 sector:
```
CARD_COMMAND = BBaaaaaa aaxxxxxx
aaaaaaaa = u32 sector

REG_ROMCTRL = 0xe1586000;
// from here, we need a reverse of cardPolledTransfer that will write u32 chunks to REG_CARD_DATA_RD
// make sure it handles unaligned buffers!
// loop until 0x200 bytes (128 u32s) are written

// instruct cart that data end
CARD_COMMAND = BCxxxxxx xxxxxxxx
REG_ROMCTRL = 0xa7586000
```
To write more than 0x200 bytes, simply loop the above.

## Misc

DLDI functions `clearStatus()` and `shutdown()` are unimplemented. No caching of any sort either, so it's just RW to card and be done with it.

Extra `REG_CARD_COMMAND[0]`s include:
- `0xb4`: send FAT file cluster map to cart mem, so the following commands work
- `0xb2/0xb3`: read game save file
- `0xb6/0xb7`: read ROM file
- `0xb6/0xbf`: read the _DS_MENU.DAT and decrypt it
