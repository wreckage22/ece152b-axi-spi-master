# Custom AXI4-Lite SPI Master Peripheral (Mode 0, 32-Bit)

> **Academic Integrity Notice:** Per UC Santa Barbara (ECE 152B) academic integrity guidelines, Verilog/IP source files and Vivado project files are intentionally omitted from this public repository. All architecture details, waveforms, TCL transactions, and ILA captures below are from behavioral simulation and Artix-7 hardware testing.

---

## Peripheral Specification

A custom synchronous SPI Master IP wrapped inside an **AXI4-Lite** slave interface for hardware-software co-design on an Artix-7 FPGA (`xc7a100t`):

- **SPI Mode:** **Mode 0** (`CPOL = 0`, `CPHA = 0`) — data sampled on rising edge (`clk_counter == 7`) and shifted out on falling edge (`clk_counter == 15`).
- **Frame Width:** **32-bit** full-duplex serialization (`bit_counter` `0 → 31`) MSB-first (`shift_reg[31]`).
- **Clock Divider:** **16:1** system-to-SPI clock ratio (`clk_counter[3:0]` counting `0 → 15`).
- **3-State Synchronous FSM (`IDLE` → `SET_SR` → `Transition`):**
  1. `IDLE`: Holds `cs_n = 1`, `spi_clk = 0`, `spi_o = 0`, and counters cleared until `ctrl == 32'h1`.
  2. `SET_SR`: Asserts `cs_n = 0`, loads `data_tx` into the 32-bit `shift_reg`, immediately presents `data_tx[31]` on `spi_o`, and flags `is_loaded = 1`.
  3. `Transition`: Entered on `ctrl == 32'h2 && is_loaded == 1`; shifts all `32` bits over `512` system cycles (`32 × 16`), latches received `shift_reg` into `data_rd` at `bit_counter == 31 && clk_counter == 15`, de-asserts `cs_n`, and returns to `IDLE`.

![3-State SPI Master FSM](assets/spi_fsm_diagram.png)

---

## AXI4-Lite Register Map (Base Address `0x44A0_0000`)

| Register | Byte Address | Direction | Signal Mapping / Function |
| :--- | :---: | :---: | :--- |
| **`slv_reg0`** | `0x44A0_0000` | Read / Write | **Control (`ctrl[31:0]`):** `0x00000001` loads `shift_reg` (`IDLE → SET_SR`); `0x00000002` triggers serialization (`SET_SR → Transition`). |
| **`slv_reg1`** | `0x44A0_0004` | Read / Write | **Transmit Data (`data_tx[31:0]`):** 32-bit payload latched into the SPI shift register. |
| **`slv_reg2`** | `0x44A0_0008` | Read Only | **Receive Data (`data_rd[31:0]`):** Refreshed every clock with deserialized MISO (`spi_i`) data upon completion. |
| **`slv_reg3`** | `0x44A0_000C` | Spare | Unused AXI4-Lite slave register slot (`4`-register template). |

---

## Behavioral Simulation & Hardware ILA Verification

### 1. RTL Simulation (`0 – 12,000 ns`)
Two back-to-back 32-bit full-duplex frames (`0x12345678` TX paired with `0x1234abcd` slave RX, followed by `0x87654321` TX paired with loopback `0x12345678`) verify exact `16:1` `spi_clk` division, active-low `cs_n` framing, and `data_rd` capture at transaction end.

| Simulation Part 1 (`0 – 5,200 ns`) | Simulation Part 2 (`5,200 – 12,000 ns`) |
| :---: | :---: |
| ![Behavioral Sim 0 to 5200 ns](assets/behavioral_sim_0_5200ns.png) | ![Behavioral Sim 5200 to 12000 ns](assets/behavioral_sim_5200_12000ns.png) |

### 2. On-Board JTAG-AXI + ILA Verification (`xc7a100t_0`)
Software transactions issued via Vivado Hardware Manager JTAG-AXI (`hw_axi_1`) wrote `0x12345678` to `slv_reg1` (`0x44A0_0004`), armed `hw_ila_1`, and stepped `slv_reg0` (`0x44A0_0000`) through `0x00000001` → `0x00000002`, capturing the physical 16:1 `spi_clk`, `cs_n`, and serial MOSI waveform on hardware.

![JTAG-AXI TCL Verification Console](assets/jtag_axi_tcl_console.png)

![Hardware ILA Capture](assets/ila_hardware_capture.png)
