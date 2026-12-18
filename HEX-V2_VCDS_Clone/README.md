# HEX-V2 VCDS Interface Clone Teardown
This is a EUR 30 Aliexpress clone of the [Ross-Tech HEX-V2](https://store.ross-tech.com/shop/vchv2_ent/) VCDS Interface.


## Information

| Information      | Description          |
|:-----------------|:---------------------|
| Manufacturer     | Ross-Tech (original) |
| Model No.        | HEX-V2               |
| Hardware Version | V2 VCDS 2021-5-10    |


## Components

| Component           | Description                                   |
|:--------------------|:----------------------------------------------|
| `Atmega162`         | Mikrocontroller                               |
| `FT232RQ`           | USB Full Speed to Serial UART IC              |
| `PALCE16V8H-10JC/4` | Universal Programmable Array Logic            |
| `SI9241A`           | Bus Transceiver                               |
| `MCP2515`           | Stand-Alone CAN Controller with SPI Interface |

## Protocol notes (open)

The data path from the board: USB into the FT232RQ, whose UART side talks to the
ATmega162 through the PALCE16V8 glue, and the ATmega162 drives the MCP2515 on SPI
for the CAN side. What the VCDS host speaks to the interface (session handshake,
framing over the UART or raw CAN passthrough) is proprietary and not documented
here; the teardown stopped at the board. Car-side CAN is 500 kbit/s ISO 15765,
standard, but the interface-side wire format is the missing piece for a spec.

## Pictures

![](vcds-clone_1.jpg)
![](vcds-clone_2.jpg)
![](vcds-clone_3.jpg)
![](vcds-clone_4.jpg)
![](vcds-clone_5.jpg)
![](vcds-clone_6.jpg)
![](vcds-clone_7.jpg)
![](vcds-clone_8.jpg)
![](vcds-clone_9.jpg)
![](vcds-clone_10.jpg)