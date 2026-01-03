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
       info   Show device and memory information

       read <file>
              Read flash memory to file

       write <file>
              Write file to flash memory

       erase  Erase flash sectors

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
              Set           TrustZone           boundaries           (requires
              --cfs1/--cfs2/--dfs/--srs1/--srs2)

       param  Show device parameter (initialization command)

       param-set <enable|disable>
              Enable/disable initialization command

       init   Initialize device (factory reset to SSD state)

       osis   Show OSIS (ID code protection) status

       key-set <type> <file>
              Inject wrapped DLM key (secdbg|nonsecdbg|rma)

       key-verify <type>
              Verify DLM key (secdbg|nonsecdbg|rma)

       ukey-set <idx> <file>
              Inject user wrapped key from file at index

       ukey-verify <idx>
              Verify user key at index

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

       -u, --uart
              Use plain UART mode (P109/P110 pins)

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

       -h, --help
              Show this help message

       -V, --version
              Show version

       See 'man radfu' for examples and detailed documentation.

ENTERING DFU MODE
       To  program  an  RA  microcontroller,  you must first enter DFU (Device
       Firmware Update) mode by activating the ROM bootloader.


   Hardware Configuration
       The MD pin controls the boot mode. When MD is LOW at reset, the MCU en-
       ters the ROM bootloader instead of running user code.


   EK-RA4M2 Development Board
       On the EK-RA4M2 evaluation  board,  jumper  J16  controls  the  MD  pin
       (P201):


       J16 Open (default)
              Single-Chip Mode - Normal operation, runs user application.


       J16 Installed
              SCI/USB  Boot  Mode  - ROM bootloader active, ready for program-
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
       info   Query and display device information  including  MCU  signature,
              firmware  version, and memory area layout. This command does not
              modify the device.


       read <file>
              Read flash memory contents to a binary file. Use -a  to  specify
              the  start address and -s for the size to read. If size is omit-
              ted, reads the entire flash area.


       write <file>
              Write a binary file to flash memory. The flash area is automati-
              cally erased before writing. Use -a to  specify  the  start  ad-
              dress. Use -v to verify the written data matches the file.


       erase  Erase flash memory sectors. Use -a and -s to specify the address
              range. Use -e (--erase-all) to perform a total area erasure.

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

USB VS UART
       RA  microcontrollers  support  two communication interfaces for the ROM
       bootloader:


   USB Mode (Default)
       Connect directly to the MCU's USB peripheral (e.g., J11  on  EK-RA4M2).
       The device appears as a Renesas USB device (VID 045B:PID 0261).


       o   Fastest option (~3 seconds for full test suite on RA4M2)

       o   Auto-detected by radfu (no -p option needed)

       o   Baud rate settings are ignored (USB handles flow control)

       o   Requires MCU with USB peripheral


   UART Mode (-u option)
       Connect  via  external  USB-UART adapter (FTDI, CH340, CP2102, etc.) to
       the MCU's SCI pins (P109/P110 on RA4M2).


       o   Requires -u flag and explicit port: radfu -u -p /dev/ttyUSB0 info

       o   Slower than USB (~10 seconds for test suite at 1.5 Mbps)

       o   Use -b to set baud rate (auto-detects adapter max rate)

       o   Works with any RA MCU (no USB peripheral required)

       o   Useful for custom boards without USB connector


   When to Use Each Mode
       l l.  Use USB when:  Use UART when:  _  MCU  has  USB  peripheral   MCU
       lacks  USB  peripheral  Dev board has USB connector   Custom board with
       SCI only Maximum speed needed     USB not available

DLM STATES
       Device Lifecycle Management (DLM) controls the security  state  of  the
       MCU.   Use  radfu  dlm to query and radfu dlm-transit <state> to change
       states.


   DLM States and Transit Values
       ssd - Secure Software Development
              Factory default state. Full access to all features. ID authenti-
              cation disabled. Firmware can be freely read/written.


       nsecsd - Non-Secure Software Development
              TrustZone development state. Secure and non-secure regions  con-
              figured.  Debug access available.


       dpl - Deployed
              Production state. Debug access restricted. ID authentication may
              be required. Intended for deployed products.


       lck_dbg - Locked Debug
              Debug interface permanently disabled. Cannot be reversed.  WARN-
              ING: This is irreversible.


       lck_boot - Locked Boot
              Boot  interface  permanently  disabled.  Device cannot be repro-
              grammed via bootloader. WARNING: This is irreversible and bricks
              the device for bootloader access.


   State Transitions
           ssd --> nsecsd --> dpl --> lck_dbg --> lck_boot
            |                  |
            +---> dpl ---------+

       State transitions are one-way. Once a device moves to a more restricted
       state, it cannot return to a less restricted state.  The  init  command
       can  reset  a device to SSD state only if the device supports it and is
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

WARNINGS
       USE AT YOUR OWN RISK

       This software is provided "as is" without warranty of any kind. The au-
       thors and contributors are not responsible for any damage to your hard-
       ware, bricked devices, or data loss resulting  from  the  use  of  this
       tool.


       o   Always  verify you have a backup of important firmware before eras-
           ing

       o   Double-check addresses and sizes before write or erase operations

       o   Ensure stable power supply during flash operations

       o   This tool is not officially supported by Renesas

EXAMPLES
       radfu info
       radfu read -a 0x0 -s 0x10000 firmware.bin
       radfu write -b 1000000 -a 0x0 -v firmware.bin
       radfu erase -a 0x0 -s 0x10000
       radfu crc -a 0x0 -s 0x10000
       radfu osis
       radfu boundary-set --cfs1 0 --cfs2 0 --dfs 0 --srs1 0 --srs2 0
       radfu -u -p /dev/ttyUSB0 info    # UART via USB-UART adapter

COPYRIGHT
       Copyright (C) Vincent Jardin <vjardin@free.fr>  Free  Mobile  2025  Li-
       cense: AGPL-3.0-or-later

SEE ALSO
       Project homepage
              https://github.com/vjardin/radfu


       Renesas documentation
              R01AN5372 - Renesas RA Family System Specifications for Standard
              Boot Firmware

radfu version 9ec422e            January 2026                         RADFU(1)
```
