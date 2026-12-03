# Week 10: I2C Master + 1602 LCD

## Goal
Add a memory-mapped I2C master peripheral in VHDL and a C driver for a 1602 LCD behind a PCF8574 I2C backpack (HD44780 controller). Display text from C code running on the PicoRV32.

## Architecture

```
PicoRV32 --mem bus--> i2c_master.vhd --SDA/SCL (open-drain)--> PCF8574 backpack --> HD44780 LCD
                      0x40003000                                I2C address 0x27
```

The CPU writes one byte to the data register, then a command (START / WRITE / STOP bits) to the control register, and polls the status register until the transfer-in-progress flag clears. The master has no clock stretching and no multi-master arbitration, which the PCF8574 does not need.

## Memory Map (Week 10 additions)

| Address | Register | Access |
|---|---|---|
| 0x40003000 | PRESCALE (SCL = 50 MHz / (4 x prescale), 125 gives 100 kHz) | R/W |
| 0x40003004 | CONTROL (write) / STATUS (read) | see below |
| 0x40003008 | DATA (TX byte written here, RX byte read from here) | R/W |

CONTROL bits: 0 = START, 1 = STOP, 2 = READ, 3 = WRITE, 4 = NACK on read.
STATUS bits: 0 = TIP (transfer in progress), 1 = RXACK (1 means the slave did not acknowledge).

## Hardware

| Signal | FPGA pin | Header |
|---|---|---|
| SDA | PIN_A2 | GPIO_0[2] |
| SCL | PIN_A3 | GPIO_0[3] |

- The pins were checked against Terasic DE0_Nano.qsf files. The pins in the original plan (C4, D4) were wrong.
- SDA and SCL are driven open-drain (drive '0' or release to 'Z'). The pull-ups are on the backpack, so the FPGA's internal pull-ups stay off.
- The FPGA bank is 3.3 V. Backpack supply used: [FILL IN: 3.3 V direct / 5 V with level shifter].

## Files

- `hw/week9/i2c_master.vhd` - I2C master peripheral
- `hw/week9/i2c_master_tb.vhd` - testbench with a behavioural slave model
- `hw/week9/soc_boot_top.vhd` - adds the I2C decode, instance and read-mux branch, plus the SDA/SCL ports
- `sw/riscv-lib/i2c.h`, `i2c.c` - `i2c_init()`, `i2c_write_byte()`, `i2c_probe()`
- `sw/riscv-lib/lcd.h`, `lcd.c` - HD44780 4-bit driver over PCF8574
- `sw/examples/i2c`, `pest`, `i2c_scan` - bring-up programs
- `upload.py` - stays connected after the ACK and prints program output

## Findings

### 1. The testbench catches protocol errors the C driver cannot
The testbench decodes START, the address byte, ACK, the data byte and STOP straight off the wire. Initial versions checked `'1'` on a pulled-up line, which resolves to `'H'`, so the slave model never triggered. Use `to_x01()` on any read from a resolved, pulled-up signal.

### 2. The bootloader ACK was lost after Week 8
Since Week 8 the UART TX source is selected by `cpu_reset_n`. The bootloader released the CPU before sending its ACK, so the multiplexer had already switched to the CPU. Fix: an `ACK_WAIT` state that releases the CPU only after the ACK has been sent.

### 3. The bootloader loads every record type except end-of-file into RAM
It also writes RAM only in whole 32-bit words and drops any trailing bytes. Sections in `link.ld` are padded to 4 bytes (`ALIGN(4)`), `.srodata`, `.sdata` and `.sbss` are included, and each HEX file is checked for unaligned or non-data records before upload.

### 4. A scan finds the address instead of guessing
`i2c_scan` probes every valid 7-bit address by sending the address byte with START and STOP and no data. The backpack answered at 0x27.

### 5. LCD timing is approximate
`ENABLE_COUNTERS` is 0, so there is no cycle counter. The delays in `lcd.c` are busy loops sized by estimate, which errs on the safe side for the HD44780 initialization sequence.

## Hardware Test

- [x] I2C master passes its testbench (START, two bytes with ACK, STOP)
- [x] `i2c_probe` receives an ACK from the backpack
- [x] `i2c_scan` finds one device at 0x27
- [x] LCD initializes and displays text from C

## Not Implemented

- Clock stretching. The master does not wait for a slave that holds SCL low. The PCF8574 does not stretch, so the LCD does not need it.
- Multi-master arbitration. The design assumes a single master.

## Not Tested

- The READ path (read command and RX data register). It is implemented, but the simulation and the driver only write.
- 400 kHz operation (prescale of about 31). Only 100 kHz was run.
- The simulated register writes hold `cs` for one clock, while the SoC holds it for two. The repeated write was traced by hand and found harmless, but it was not simulated.
