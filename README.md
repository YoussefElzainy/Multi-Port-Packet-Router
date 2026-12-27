# Multi-Port Packet Router

A four-port packet router in Verilog HDL, developed as the final project of the Digital IC Design Using FPGA course.

**Team:** Youssef Hossam Eldeen Elzainy, Fares Nagah Ibrahim, Yehia Omar

## Overview Diagram

![Multi-Port Packet Router overview diagram](docs/overview.png)

## Data Path

Four synchronous FIFOs (depth 16) buffer the input ports. A round-robin arbiter selects a non-empty FIFO, and the routing block forwards each packet according to its destination field. Ports 0 to 2 connect to RAM nodes; port 3 is driven and observed by the testbench.

## Packet Format (24 bits)

| Bits | Field |
|---|---|
| 23:22 | Destination port |
| 21 | 1 = write, 0 = read |
| 20:16 | Memory address |
| 15:0 | Data |

## Source Files

| File | Contents |
|---|---|
| `Design/Router/` | FIFO, arbiter, routing block and router top |
| `Design/Memory/ram.v` | Memory node that answers read requests |
| `Design/Top Module/` | Network top and testbench |

## Simulation

The testbench writes to the three memory nodes, reads the values back through port 3 and reports pass or fail.

```bash
iverilog -g2012 -o router.vvp Design/*/*.v
vvp router.vvp
```

## Waveforms and Schematics

The images below were captured from an earlier revision of the RTL, before the FIFO read control was changed to wait for the routing block.

<img width="1836" height="672" alt="image" src="https://github.com/user-attachments/assets/b88bbbce-1d56-43f1-953c-6042d0ea4e10" />
<img width="1166" height="664" alt="image" src="https://github.com/user-attachments/assets/24961859-18b8-4781-aec0-4f582cb55f18" />
<img width="1899" height="663" alt="image" src="https://github.com/user-attachments/assets/da6a6d96-b93d-4dcb-880e-c721aae6d0eb" />
<img width="561" height="971" alt="image" src="https://github.com/user-attachments/assets/00b51f48-6f0f-4c04-9a8e-eb5a6a2682e5" />
<img width="986" height="546" alt="image" src="https://github.com/user-attachments/assets/5600bdeb-cebd-49ad-ace5-580736a4d1c4" />
