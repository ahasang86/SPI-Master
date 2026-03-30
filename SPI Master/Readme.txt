SPI Master Controller (SystemVerilog)
A fully synthesizable SPI Master module featuring configurable clock polarity/phase (CPOL/CPHA), programmable clock divider, and built‑in TX/RX FIFOs. Designed for FPGA/ASIC use and suitable for embedded communication with sensors, ADCs, DACs, flash memory, and microcontrollers.

🚀 Features
Configurable SPI Mode

Supports all 4 SPI modes (CPOL/CPHA)

Programmable Clock Divider

Adjustable SCLK frequency

Built‑in FIFOs

TX FIFO for queued writes

RX FIFO for captured data

Full‑Duplex Operation

Simultaneous MOSI transmit and MISO receive

Clean, synthesizable SystemVerilog

Modular design suitable for FPGA or ASIC integration

SPI Signals
Signal	Direction	Description
sclk	Output	SPI clock
mosi	Output	Master‑out data
miso	Input	Slave‑out data
cs_n	Output	Active‑low chip select

nternal Architecture
Clock Divider → Generates SCLK from system clock

Shifter TX → Shifts out MOSI bits MSB‑first

Shifter RX → Captures MISO bits

Bit Counter → Tracks 8‑bit frame

TX FIFO → Buffers outgoing bytes

RX FIFO → Stores received bytes

Transfer FSM → Controls CS, shifting, and loading
