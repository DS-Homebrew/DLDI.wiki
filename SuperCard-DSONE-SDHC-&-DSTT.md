# SuperCard DSONE SDHC / DSTT

This page documents a subset of extra card commands found in the DSTT, as well as the SuperCard DSONE SDHC's SD code, herein DSTT and DSONE, respectively. This page was written by [lifehackerhansol](https://github.com/lifehackerhansol), based on original research as well as BSD-3-Clause licensed code from SuperCard team and Cluny.

## Commands: what are they, what do they do (or at least some of them)

Below are a list of commands found in the DSONE's FOSS driver in u64, as follows:

`XXXXXXXX XXXXXXXX`

Each two digits, from left to right, is `REG_CARD_COMMAND[0]` to `REG_CARD_COMMAND[7]` as defined in libnds.    
Lowercase `x` will imply that this is unused. Any others are explained.

### Generic commands
The following commands are often chained with other commands sent prior.

`70aaaaaa aaxxxxxx`
- `aaaaaaaa` = u32 address (highest bit to lowest bit)
- Seems to read from the device's PSRAM? Not confirmed.
- The only known use case of this command is to check whether the DSONE has an SD or SDHC inserted, by passing the address 0x7fa00-0x20.
    - This will be important later: When SD, address must be `<<9`. When SDHC, address is verbatim.
- This command seems to always return 1 on the DSTT, according to Taiju Yamada. 
    - Instead, DSTT's bootloader writes 1/0 to 0x027FFC24 in main RAM. Very reliable, thank you DSTT team.

### Read/write common commands
These are usually chained with other commands: you will see the usage down the list.

`50xxxxxx xxxxxxxx`
- Check if the SD is busy. CARD_BUSY / CARD_DATA_READY wasn't enough, it seems.
- Returns 1 if busy, 0 if not. It is recommended to loop 0x50 until this value returns 0.

`52xxxxxx xxxxxxxx`
- This gets the cart's reply from the previous command sent.
- This command goes along with 0x50: almost all operations follow this procedure:
    - ?? command sent
    - 0x50 wait
    - 0x52 get reply
- Not much research has been done on what this actually returns, other than that it is needed to flush the response or the hardware will lock.

`51xxxxxx xx1201xx`
- `12` = command
    - This command is a part of batch read/writes; it notifies the hardware that the previously read or written 0x200 bytes was the last chunk to be read or written
        - For read operations, this is the last command sent
        - For write operations, there *must* still be a write end command sent after this: will be listed later in this list.
- `01` = mode
    - uncertain what this is yet
- After sending this command, loop 0x50 to wait, then 0x52 to flush the command reply.

### Read-specific commands
These commands are specifically for reading from the SD.

`51xxxxxx xxxx07xx`
- This command signals that it is not done sequential reading yet. Hardware will wait for the next 0x80/0x81 command.

`53aaaaaa aaxxxxxx`
- `aaaaaaaa` = u32 sector address (highest bit to lowest bit)
    - << 9 if non-SDHC
- This command initiates a single-page read: that is, it reads one 0x200 byte chunk.

`54aaaaaa aaxxxxxx`
- `aaaaaaaa` = u32 sector address (highest bit to lowest bit)
    - << 9 if non-SDHC
- This command initiates a batch read: that is, it will read several 0x200 chunks with less delay than 0x53.

`80xxxxxx xxxxxxxx`
- This command appears to be a wait until the SD is ready to deliver a 0x200 byte chunk.
- This must be sent before every 0x200 chunk read.

`81xxxxxx xxxxxxxx`
- This command starts the 0x200 chunk read.
- In single-page reads, this is the last command sent.
- In batch reads, after this command send 0x51 with mode 7 to read the next 0x200 byte, or 0x51 with cmd 12 mode 1 to end batch read.

### Write-specific commands
`51aaaaaa aa1801xx`
- `aaaaaaaa` = u32 sector address (highest bit to lowest bit)
    - << 9 if non-SDHC
- `18` = command
    - This command notifies the hardware that it is about to write a single 0x200 byte buffer to SD.
- `01` = mode
    - uncertain what this is yet
- After sending this command, loop 0x50 to wait, then 0x52 to flush the command reply.

`51aaaaaa aa1901xx`
- `aaaaaaaa` = u32 sector address (highest bit to lowest bit)
    - << 9 if non-SDHC
- `19` = command
    - This command notifies the hardware that it is about to batch write multiple 0x200 byte buffers to SD.
    - The single-page write command requires a lot of start/end/wait card commands, this cuts away all of that.
- `01` = mode
    - uncertain what this is yet
- After sending this command, loop 0x50 to wait, then 0x52 to flush the command reply.

`56xxxxxx xxxxxxxx`
- This command ends any write.
- If this is a batch write, make sure the command ran before this was `51xxxxxx xx1201xx`! Otherwise the hardware will lock up!
- After sending this command, loop 0x50 to wait until hardware is idle.

`82xxxxxx xxxxxxxx`
- This command starts the 0x200 chunk write.
- From here a reverse cardPolledTransfer can be done; copy a u32 to REG_CARD_DATA_RD, wait for CARD_DATA_READY, loop until 0x200 complete
- After 0x200 bytes are written, loop 0x50 to wait for card ready, then send 0x56 command (detailed usage in its own command subbullet)
- In batch writes, if the current 0x200 byte chunk is the last chunk, pass `51xxxxxx xx1201xx`, then pass 0x56 command. Make sure to wait and/or flush as described in each of the commands

As you can see, very messy :). Let me know if this needs to be cleared up, because frankly this needs to be shown with actual code...


## Existing FOSS code

Free and open-source implemenations of the DSONE SD driver can be found on Chishm's website with the names `scdssdhc` and `scdssdhc1`. They are also archived in this repository. Both are licensed under BSD-3-Clause. However, these only implement single-page R/W, and this is VERY SLOW.

A bug is present in these drivers: the driver will attempt to save the SD/SDHC check to some place in RAM (rewritable!). Do not do this, just add a global boolean within the driver instead.

To make the `scdssdhc*` drivers work on DSTT INCLUDING the SD/SDHC checks, remove the SDHC command (0x70), and instead read the value that the DSTT firmware writes to 0x027FFC24. 1 = SDHC, 0 = SD. Unfortunately, this is volatile, and may be rewritten by some other homebrew app that doesn't know better... A hack is to disable `FIX_BSS` and save the int there, but even this is unreliable. Until there is a fix, just make separate SD driver and SDHC driver, and leave it to the user to figure out which one to use.

The ideal DLDI will check whether there is only one sector to RW and launch the single-page access function, and if more than one sector run a batch RW.

### Model quirks
- Timebomb clones
  - For whatever reason, timebombed carts (r4i-sdhc.com, etc) cannot do both sequential read and single read. You can't do `if num_sectors > 1, then do sequential. else, do single`
  - Attempts to mix them have shown the cart to infinitely loop on command 0x80.
  - To make a DSTT-universal driver, it is recommended to only use sequential reads for all reads.