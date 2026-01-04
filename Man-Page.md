# radfu(1) Manual Page

> This page is auto-generated from the radfu.1 man page.
> After installation, also available via: `man radfu`

---

```
RADFU(1)                         User Commands                        RADFU(1)

NAME
       radfu - Renesas RA Device Firmware Update tool

SYNOPSIS
       radfu <command> [options] [file]

DESCRIPTION
       radfu  is  a  flash programming tool for Renesas RA microcontroller se-
       ries.  It communicates with the  built-in  ROM  bootloader  to  perform
       firmware update operations via USB or UART/SCI interfaces.

       The  tool implements the Renesas RA Standard Boot Firmware protocol and
       supports the following MCU series:


       RA4 Series (Cortex-M4/M23)
              Tested and fully supported. Uses boot code 0xC3.


       RA2 Series (Cortex-M23)
              Should work, uses boot code 0xC3.


       RA6 Series (Cortex-M33)
              Should work, uses boot code 0xC6.

   Commands:
       status Show comprehensive device status with ASCII diagram

       info   Show device and memory information

       read <file>
              Read flash memory to file

       write <file>[:<addr>] ...
              Write file(s) to flash memory

       verify <file>
              Verify flash memory against file

       erase  Erase flash sectors

       blank-check
              Check if flash region is erased (code flash only)

       crc    Calculate CRC-32 of flash region

       dlm    Show Device Lifecycle Management state

       dlm-transit <state>
              Transition DLM state (ssd/nsecsd/dpl/lck_dbg/lck_boot)

       dlm-auth <state> <key>
              Authenticated DLM transition (ssd/nsecsd/rma_req)

              Key format: file:<path> or hex:<32_hex_chars>

       boundary
              Show secure/non-secure boundary settings

       boundary-set
              Set TrustZone boundaries (--file <rpd> or explicit options)

       param  Show device parameter (initialization command)

       param-set <enable|disable>
              Enable/disable initialization command

       init   Initialize device (factory reset to SSD state)

       osis   Show OSIS (ID code protection) status

       config-read
              Read and display config area contents

       backup <file>
              Backup all flash to file (requires .hex or .srec)

              restore <file> Restore flash from backup (full erase then write)
              key-set <type> <file>    Inject  wrapped  DLM  key  (secdbg|non-
              secdbg|rma)  key-verify <type>       Verify DLM key (secdbg|non-
              secdbg|rma) ukey-set <idx> <file>   Inject user wrapped key from
              file at index ukey-verify <idx>       Verify user key  at  index
              raw  <cmd> [data...]     Send raw command (hex bytes) for proto-
              col analysis

OPTIONS
       -p, --port <dev>
              Serial port (auto-detect if omitted)

       -a, --address <hex>
              Start address (default: 0x0)

       -s, --size <hex>
              Size in bytes

       -b, --baudrate <n>
              Set UART baud rate (default: 9600)

       -i, --id <hex>
              ID code for authentication (32 hex chars)

       -e, --erase-all
              Erase all areas using ALeRASE magic ID

       -v, --verify
              Verify after write

       -f, --input-format <fmt>
              Input file format (auto/bin/ihex/srec)

       -F, --output-format <fmt> Output file format (auto/bin/ihex/srec)

       --area <type>
              Select memory area (code/data/config or KOA value)

       --bank <n>
              Select bank for dual bank mode (0 or 1)

       -u, --uart
              Use plain UART mode (P109/P110 pins)

       -q, --quiet
              Suppress progress bar output

       --cfs1 <KB>
              Code flash secure region size without NSC

       --cfs2 <KB>
              Code flash secure region size (total)

       --dfs <KB>
              Data flash secure region size

       --srs1 <KB>
              SRAM secure region size without NSC

       --srs2 <KB>
              SRAM secure region size (total)

       --file <rpd>
              Load boundary settings from .rpd file

       -h, --help
              Show this help message

       -V, --version
              Show version

       See 'man radfu' for examples and detailed documentation.

ENTERING DFU MODE
       To program an RA microcontroller, you  must  first  enter  DFU  (Device
       Firmware Update) mode by activating the ROM bootloader.


   Hardware Configuration
       The MD pin controls the boot mode. When MD is LOW at reset, the MCU en-
       ters the ROM bootloader instead of running user code.


   EK-RA4M2 Development Board
       On  the  EK-RA4M2  evaluation  board,  jumper  J16  controls the MD pin
       (P201):


       J16 Open (default)
              Single-Chip Mode - Normal operation, runs user application.


       J16 Installed
              SCI/USB Boot Mode - ROM bootloader active,  ready  for  program-
              ming.


   Entering DFU Mode on EK-RA4M2
       1.  Install jumper on J16 (shorts P201/MD to GND)

       2.  Connect USB cable to Device USB port (J11) - not the Debug USB

       3.  Press RESET button

       4.  MCU enters ROM bootloader and appears as USB device


   Returning to Normal Mode
       1.  Remove jumper from J16

       2.  Press RESET button

       3.  MCU runs your application

COMMANDS
       info   Query  and  display  device information including MCU signature,
              firmware version, and memory area layout. This command does  not
              modify the device.


       read <file>
              Read  flash  memory  contents  to  a file. Use -a to specify the
              start address and -s for the size to read. If size  is  omitted,
              reads the entire flash area. Use -F to specify the output format
              (auto-detected  by  default  from extension). Supported formats:
              binary (.bin), Intel HEX (.hex), and Motorola  S-record  (.srec,
              .s19, .s37).


       write <file>[:<addr>] [<file>:<addr>] ...
              Write one or more firmware files to flash memory. The flash area
              is  automatically  erased before writing. Supports binary, Intel
              HEX, and Motorola S-record formats.

              For single file mode, use -a to specify the  start  address  (if
              omitted  and the file contains address information, the embedded
              address is used).

              For multi-file mode, append the address  after  a  colon  (e.g.,
              app.bin:0x10000).  Files without an address use the embedded ad-
              dress  (for  HEX/S-record)  or 0x0.  Use -f to specify the input
              format and -v to verify after writing.

                  radfu write boot.bin:0x0 app.bin:0x10000 data.bin:0x08000000
                  radfu write -v firmware.hex config.bin:0x08000000


       verify <file>
              Verify flash memory contents against a firmware  file.  Supports
              binary,  Intel  HEX,  and  Motorola  S-record formats. Use -f to
              specify the format (auto-detected by  default  from  extension).
              Use  -a  to  specify  the start address (if omitted and the file
              contains address information, the embedded address is used). Use
              -s to specify the size. If size is omitted,  verifies  the  file
              size.  Reports the first mismatch if any.


       erase  Erase flash memory sectors. Use -a and -s to specify the address
              range. Use -e (--erase-all) to perform a total area erasure.


       blank-check
              Check  if  a flash memory region is erased (all bytes are 0xFF).
              Use -a to specify the start address and -s to specify the  size.
              Reports the first non-blank byte if the check fails.


       config-read
              Read  and  display the config area contents. Shows a status sum-
              mary indicating whether the area is factory default  (all  0xFF)
              or  has  been  configured, then displays parsed block protection
              settings (BPS, PBPS, FSPR), followed by a hex dump  of  the  raw
              contents.  Block protection bits indicate which flash blocks are
              protected from programming/erasure. A  value  of  0  means  pro-
              tected,  1  means unprotected. PBPS (Permanent Block Protection)
              cannot be reversed once set to 0.


       backup <file>
              Backup all readable flash areas to a  single  file.  Reads  code
              flash,  data  flash,  and config area and saves them to an Intel
              HEX or Motorola S-record file.

              Only Intel HEX (.hex) and S-record  (.srec,  .s19)  formats  are
              supported  because  they can represent non-contiguous memory re-
              gions (code flash at 0x0, data flash at 0x08000000). Binary for-
              mat is not supported for backup.

              Use -F to explicitly specify the output  format,  or  let  radfu
              auto-detect from the file extension.

                  radfu backup device_backup.hex        # Intel HEX format
                  radfu backup device_backup.srec       # S-record format
                  radfu backup -F srec backup.dat       # Force S-record format


       restore <file>
              Restore  flash  from  a  backup file. Performs a full chip erase
              (code flash and data flash),  then  writes  all  data  from  the
              backup file to flash.

              The backup file must be in Intel HEX or Motorola S-record format
              with  embedded address information. Use -v to verify each region
              after writing.

              WARNING: This command erases all  code  and  data  flash  before
              writing.  Make  sure  you  have a valid backup before using this
              command.

                  radfu restore device_backup.hex       # Restore from Intel HEX
                  radfu restore -v device_backup.hex    # Restore with verification
                  radfu restore device_backup.srec      # Restore from S-record


       raw <cmd> [data...]
              Send a raw bootloader command for protocol exploration  and  de-
              bugging.  The command byte and optional data bytes are specified
              as hexadecimal values (with or without 0x prefix). Displays  de-
              tailed TX/RX packet analysis including field-by-field breakdown,
              checksum  verification,  and  interpretation  of  known response
              fields.

              This command is useful for:

       o   Exploring undocumented bootloader commands

       o   Debugging protocol issues

       o   Security research and reverse engineering

       o   Testing device behavior with specific command sequences


   Output Format
       The command displays:

       o   Raw hexdump of transmitted and received packets

       o   Field  analysis:  SOH/SOD,  length,  command/response  code,  data,
           checksum, ETX

       o   Interpretation of known fields (addresses, DLM states, error codes,
           etc.)

       o   Checksum validation status


   Examples
       radfu raw 0x3A                    # Signature request (device info)
       radfu raw 0x3B 0x00               # Area information for area 0
       radfu raw 0x2C                    # DLM state request
       radfu raw 0x15 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0xFF  # Read 256 bytes from 0x0
       radfu raw 0x99                    # Test unknown command (returns error)

ID AUTHENTICATION
       Some  RA  devices  have ID code protection enabled. To access protected
       devices, you must provide the correct 16-byte ID code using the -i  op-
       tion.

       The  ID  code  must be specified as 32 hexadecimal characters (with op-
       tional 0x prefix):

           radfu info -i 0102030405060708090A0B0C0D0E0F10


   ALeRASE Magic ID
       The special ID code "ALeRASE" (followed by 0xFF padding) triggers a to-
       tal area erasure on devices that support it. Use -e (--erase-all) as  a
       shortcut:

           radfu erase -e

BAUD RATE
       When using UART/SCI (not USB), the baud rate can be configured with -b.
       Supported rates depend on the MCU's SCI clock:


       RA4 Series (24 MHz SCI)
              9600, 115200, 230400, 460800, 921600, 1000000, 1500000


       RA6 Series (60 MHz SCI)
              9600 to 4000000 (including 2000000, 3000000, 3500000)

              USB communication is not affected by baud rate settings.

INPUT FORMATS
       The  write  and verify commands support multiple firmware file formats.
       Use -f to explicitly specify the format, or let radfu auto-detect  from
       the file extension.


   Supported Formats
       binary (bin)
              Raw  binary  data. Extensions: .bin, .dat, or any unknown exten-
              sion.  No address information; use -a to specify the target  ad-
              dress.


       ihex (Intel HEX)
              Intel  HEX  format  with  embedded  address records. Extensions:
              .hex, .ihex.  Supports extended segment address  (type  02)  and
              extended linear address (type 04).


       srec (Motorola S-record)
              Motorola  S-record  format  with embedded addresses. Extensions:
              .srec,  .s19,  .s28,  .s37,  .mot.   Supports  S1  (16-bit),  S2
              (24-bit), and S3 (32-bit) address records.


   Address Handling
       When  using  Intel  HEX or S-record files that contain address informa-
       tion:

       o   If -a is omitted, the address from the file is used automatically

       o   If -a is specified, it overrides the embedded address

       o   Binary files always require -a (defaults to 0x0)


   Examples
       radfu write firmware.hex              # Auto-detect Intel HEX, use embedded address
       radfu write -f srec app.bin           # Force S-record parsing on .bin file
       radfu write -a 0x10000 app.s19        # Override embedded address
       radfu write -f bin -a 0x0 data.dat    # Force binary, explicit address
       radfu verify firmware.hex             # Verify flash against Intel HEX file
       radfu verify -a 0x08000000 app.s19    # Verify at explicit address

OUTPUT FORMATS
       The read command supports multiple output file formats.  Use -F to  ex-
       plicitly specify the format, or let radfu auto-detect from the file ex-
       tension.


   Supported Formats
       binary (bin)
              Raw  binary  data. Extensions: .bin, .dat, or any unknown exten-
              sion.  No address information included; only raw flash data.


       ihex (Intel HEX)
              Intel HEX format with extended linear address records (type  04)
              for addresses above 64KB. Extensions: .hex, .ihex.


       srec (Motorola S-record)
              Motorola S-record format with S0 header, S3 data records (32-bit
              addresses),  and  S7  end record. Extensions: .srec, .s19, .s28,
              .s37, .mot.


   Examples
       radfu read -a 0x0 -s 0x10000 firmware.hex    # Auto-detect Intel HEX output
       radfu read -a 0x0 -s 0x10000 -F srec out.dat # Force S-record format
       radfu read -a 0x08000000 -s 0x2000 data.bin  # Binary output

AREA SELECTION
       The --area option selects a memory area by type  instead  of  requiring
       explicit  address and size. This simplifies operations on data flash or
       config areas where addresses differ between MCU variants.


   Area Types
       code   User/code flash area (KOA=0x00). The  primary  firmware  storage
              area.  Typically starts at 0x00000000.

       data   Data flash area (KOA=0x10). Non-volatile storage for application
              data.  Typically starts at 0x08000000.

       config Configuration  area  (KOA=0x20).  Contains block protection set-
              tings, boot flags, and other device configuration. Read-only for
              most operations.


   Usage
       When --area is specified, the address and size are automatically deter-
       mined from the device's area information response. You can still use -a
       and -s to override the defaults.


   Examples
       radfu read --area data data.bin           # Read entire data flash
       radfu erase --area data                   # Erase data flash
       radfu blank-check --area data             # Check data flash is erased
       radfu crc --area config                   # CRC of config area
       radfu write --area data eeprom.bin        # Write to data flash

USB VS UART
       RA microcontrollers support two communication interfaces  for  the  ROM
       bootloader:


   USB Mode (Default)
       Connect  directly  to the MCU's USB peripheral (e.g., J11 on EK-RA4M2).
       The device appears as a Renesas USB device (VID 045B:PID 0261).


       o   Fastest option (~3 seconds for full test suite on RA4M2)

       o   Auto-detected by radfu (no -p option needed)

       o   Baud rate settings are ignored (USB handles flow control)

       o   Requires MCU with USB peripheral


   UART Mode (-u option)
       Connect via external USB-UART adapter (FTDI, CH340,  CP2102,  etc.)  to
       the MCU's SCI pins (P109/P110 on RA4M2).


       o   Requires -u flag and explicit port: radfu -u -p /dev/ttyUSB0 info

       o   Slower than USB (~10 seconds for test suite at 1.5 Mbps)

       o   Use -b to set baud rate (auto-detects adapter max rate)

       o   Works with any RA MCU (no USB peripheral required)

       o   Useful for custom boards without USB connector


   When to Use Each Mode
       l  l.   Use  USB  when:  Use  UART when: _ MCU has USB peripheral   MCU
       lacks USB peripheral Dev board has USB  connector   Custom  board  with
       SCI only Maximum speed needed     USB not available

DLM STATES
       Device  Lifecycle  Management  (DLM) controls the security state of the
       MCU.  Use radfu dlm to query and radfu dlm-transit  <state>  to  change
       states.


   DLM States and Transit Values
       ssd - Secure Software Development
              Factory default state. Full access to all features. ID authenti-
              cation disabled. Firmware can be freely read/written.


       nsecsd - Non-Secure Software Development
              TrustZone  development state. Secure and non-secure regions con-
              figured.  Debug access available.


       dpl - Deployed
              Production state. Debug access restricted. ID authentication may
              be required. Intended for deployed products.


       lck_dbg - Locked Debug
              Debug interface permanently disabled. Cannot be reversed.  WARN-
              ING: This is irreversible.


       lck_boot - Locked Boot
              Boot interface permanently disabled.  Device  cannot  be  repro-
              grammed via bootloader. WARNING: This is irreversible and bricks
              the device for bootloader access.


   State Transitions
           ssd --> nsecsd --> dpl --> lck_dbg --> lck_boot
            |                  |
            +---> dpl ---------+

       State transitions are one-way. Once a device moves to a more restricted
       state,  it  cannot  return to a less restricted state. The init command
       can reset a device to SSD state only if the device supports it  and  is
       not in a locked state.


   DLM State Transition Examples
       Forward transition (locking):
           $ radfu dlm-transit dpl
           DLM state transition: SSD (0x02) -> DPL (0x04)
           DLM transit complete: SSD -> DPL

       Authenticated regression (unlocking without erase):
           $ radfu dlm-auth nsecsd hex:000102030405060708090A0B0C0D0E0F
           DLM state transition: DPL (0x04) -> NSECSD (0x03)
           Authenticating with NONSECDBG_KEY...
           Received challenge: 1A2B3C4D5E6F7A8B9C0D1E2F3A4B5C6D
           Computed response: 8F7E6D5C4B3A2918F7E6D5C4B3A29180...
           DLM authentication successful: DPL -> NSECSD

       Factory reset (erases flash):
           $ radfu init
           DLM state transition: DPL (0x04) -> SSD (0x02)
           Initializing device (factory reset)...
           WARNING: This will erase all flash areas and reset boundaries!
           Initialize complete: DPL -> SSD


   Command Summary
       radfu dlm                      # Show current DLM state
       radfu dlm-transit ssd          # Transition to SSD (from CM only)
       radfu dlm-transit nsecsd       # Transition to NSECSD
       radfu dlm-transit dpl          # Transition to Deployed
       radfu dlm-transit lck_dbg      # Lock debug (IRREVERSIBLE)
       radfu dlm-transit lck_boot     # Lock boot interface (IRREVERSIBLE)
       radfu dlm-auth ssd file:key    # Regress NSECSD -> SSD (SECDBG_KEY)
       radfu dlm-auth nsecsd hex:...  # Regress DPL -> NSECSD (NONSECDBG_KEY)
       radfu dlm-auth rma_req file:k  # Enter RMA (erases flash!)
       radfu init                     # Factory reset to SSD (erases flash)

PROGRESS DISPLAY
       During  read, write, verify, and blank-check operations, radfu displays
       a progress bar with transfer speed and estimated time remaining:

       Writing: [###############...............] 50% (32768/65536) 125.3 KB/s ETA 2s

       The -q (--quiet) option suppresses progress output. This is useful  for
       scripting or when running operations in the background.

BOUNDARY FILE SUPPORT
       The  boundary-set  command  can load TrustZone boundary settings from a
       Renesas Partition Data (.rpd) file using --file. This format is  gener-
       ated by e2studio, Zephyr, and other toolchains.


   RPD File Format
       The .rpd file is a text file with key=value pairs:

       FLASH_S_SIZE=0x8000      # Secure code flash (bytes) -> CFS1
       FLASH_C_SIZE=0x10000     # Code flash with NSC (bytes) -> CFS2
       DATA_FLASH_S_SIZE=0x1000 # Secure data flash (bytes) -> DFS
       RAM_S_SIZE=0x4000        # Secure SRAM (bytes) -> SRS1
       RAM_C_SIZE=0x8000        # SRAM with NSC (bytes) -> SRS2

       Values are in bytes with 0x prefix and automatically converted to KB.


   Example
       radfu boundary-set --file build/zephyr/zephyr.rpd
       Loaded boundary settings from build/zephyr/zephyr.rpd:
         CFS1: 32 KB, CFS2: 64 KB, DFS: 8 KB
         SRS1: 16 KB, SRS2: 32 KB
       Boundary settings stored successfully

WARNINGS
       USE AT YOUR OWN RISK

       This software is provided "as is" without warranty of any kind. The au-
       thors and contributors are not responsible for any damage to your hard-
       ware,  bricked  devices,  or  data  loss resulting from the use of this
       tool.


       o   Always verify you have a backup of important firmware before  eras-
           ing

       o   Double-check addresses and sizes before write or erase operations

       o   Ensure stable power supply during flash operations

       o   This tool is not officially supported by Renesas

EXAMPLES
       radfu info
       radfu read -a 0x0 -s 0x10000 firmware.bin
       radfu read -a 0x0 -s 0x10000 firmware.hex        # Intel HEX output
       radfu read -a 0x0 -s 0x10000 -F srec firmware.s19  # S-record output
       radfu write -b 1000000 -a 0x0 -v firmware.bin
       radfu verify -a 0x0 firmware.bin
       radfu erase -a 0x0 -s 0x10000
       radfu blank-check -a 0x0 -s 0x10000
       radfu crc -a 0x0 -s 0x10000
       radfu backup device_backup.hex
       radfu backup device_backup.srec
       radfu restore device_backup.hex
       radfu restore -v device_backup.hex
       radfu osis
       radfu config-read
       radfu boundary-set --cfs1 0 --cfs2 0 --dfs 0 --srs1 0 --srs2 0
       radfu boundary-set --file zephyr.rpd    # Load from .rpd file
       radfu -u -p /dev/ttyUSB0 info    # UART via USB-UART adapter
       radfu write -q firmware.bin      # Write without progress bar
       radfu raw 0x3A                   # Raw protocol exploration
       radfu raw 0x3B 0x00              # Area info with data byte

COPYRIGHT
       Copyright  (C)  Vincent  Jardin  <vjardin@free.fr> Free Mobile 2025 Li-
       cense: AGPL-3.0-or-later

SEE ALSO
       Project homepage
              https://github.com/vjardin/radfu


       Renesas documentation
              R01AN5372 - Renesas RA Family System Specifications for Standard
              Boot Firmware

radfu version 187babe            January 2026                         RADFU(1)
```
