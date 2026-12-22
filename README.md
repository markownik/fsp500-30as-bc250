# FSP500-30AS PS_ON adapter for the AMD BC-250

This 36 × 30 mm adapter starts the FSP500-30AS power supply with a push button and
switches it off after the BC-250 shuts down. It senses the BC-250's power state through
`CPU_FAN1` and supplies two PWM fans from the PSU's 12 V rail.

[Schematic](docs/schematic.pdf) · [Assembly drawing](docs/assembly_top.png) ·
[Bill of materials](fab/bom.csv) · [Gerbers and drill files](fab/bc250_pson_adapter_gerbers.zip)

<img src="docs/board_3d.png" width="48%" alt="Rev B adapter with the 10-pin PSU header in front and three fan headers behind it">
<img src="docs/board_top.png" width="42%" alt="Top view with FAN IN, OUT1 and OUT2 along the upper edge and the push button on the left">

## Connections

**Set the BC-250's `AUTO_PWRON1` jumper to pins 1–2** so the board starts when it
receives 12 V. Keep the BC-250's main power cable connected to the PSU. The adapter
controls the PSU through its 10-pin plug.

| Rev B marking | Reference | Connection |
|---|---|---|
| 10-pin header | J1 | FSP500-30AS cable, latch toward the board edge |
| FAN IN | J2 | BC-250 `CPU_FAN1` via a straight-through four-wire cable |
| OUT1 | J3 | Primary fan. Returns its tachometer signal to the BC-250. |
| OUT2 | J4 | Second fan. Shares the PWM signal with OUT1. Pin 3 is unused. |
| B+ / B− | J7 / J8 | Normally open momentary button in parallel with SW1 |
| OUT | J9 | Optional open-drain output to the signal pad of the BC-250 power button |
| L+ / L− | J5 / J6 | External LED, anode to L+ and cathode to L− |
| 12V / GND | J10 / J11 | Auxiliary 12 V output while the PSU is on |
| GND next to OUT | J12 | Common ground |

**OUT1, OUT2 and the 12V pad share one resettable fuse** (F1, 1.5 A hold current).
Include both fans and any auxiliary load in the total. The 12 V line on FAN IN
only senses the BC-250's power state.

### PSU plug

Look into the **contact side of the cable plug** with the latch at the top.
The numbers are J1 pad numbers. The [bottom view](docs/board_bottom.png) shows
the corresponding labels on the solder side.

| Row | First (left) | Second | Centre | Fourth | Fifth (right) |
|---|---|---|---|---|---|
| Latch | 6 · 3.3 V | 7 · GND | 8 · PS_ON | 9 · GND | 10 · GND |
| Opposite | 1 · 3.3 V | 2 · GND | 3 · +5VSB | 4 · 12 V | 5 · 12 V |

The adapter leaves J1 pads 1, 2, 6 and 10 unconnected.

### FAN IN cable

Use a four-pin female fan plug at each end. Wire each pin to the same number
at the other end.

| Pin | FAN IN (J2) | OUT1 (J3) | OUT2 (J4) |
|---|---|---|---|
| 1 | Ground | Ground | Ground |
| 2 | 12 V sense from BC-250 | Fused 12 V | Fused 12 V |
| 3 | Tachometer input to BC-250 | Fan speed signal | Unconnected |
| 4 | PWM from BC-250 | PWM | PWM |

For a custom cable, use two four-position housings, eight matching crimp contacts
and four wires. Crimp both ends of each wire and seat the contacts until they latch.
Before connecting the cable, check continuity from pin 1 to pin 1 through pin 4 to
pin 4 and check for shorts between pins.

## Assembly

Open [boardview.html](docs/boardview.html) locally in a browser to highlight parts,
inspect pad connections and follow the soldering checklist. The bottom view shows
the board as seen from the solder side.

1. With the fan headers along the top edge, fit the surface-mount parts first.
   The cathode bands on D1 and D2 face right. The cathode of D3 faces left, toward F1.
2. Leave **JP1 open** for a bare external LED. R7 provides 330 Ω in series with the
   LED. Bridge JP1 only for a 5 V indicator with its own resistor (250 mA maximum).
3. Fit SW1 and the three fan headers. Face the guide walls toward the top edge.
4. **Fit J1 with its latch tab toward the bottom edge.** The footprint also accepts
   the header rotated 180°, which would interchange +5VSB and PS_ON and misroute
   the 12 V supply. Use a header without locating pegs.

## First power-up

1. Before connecting J1, compare the PSU plug with the pinout above using a multimeter.
   Measure relative to GND. Pin 3 supplies 5 V in standby and pins 4 and 5 supply 12 V
   with the PSU running. **Do not connect the adapter if the pinout differs.**
2. Disconnect mains power before changing connections. Connect only J1, restore power
   and tap SW1. D3 should light and the 12V pad should reach 12 V. With FAN IN
   disconnected, the PSU should switch off again after a few seconds.
3. Disconnect mains power, connect the BC-250 and the FAN IN cable, and plug the
   primary fan into OUT1. Restore power and press SW1 to start the system.

## Power control

Pressing SW1 charges C1 and C2 through D1. Q1 pulls `PS_ON` low, starting the PSU
and lighting D3. The capacitors hold Q1 on for about 4–9 seconds, giving the BC-250
time to start. When pin 2 of `CPU_FAN1` rises to 12 V, R1 and D2 keep Q1 on.

After shutdown, pin 2 must drop to 0 V. C1 and C2 then discharge through R2 and
the PSU switches off after about 5–10 seconds. If pin 2 stays at 12 V, the PSU
stays on. If the PSU cuts out during boot, check the FAN IN cable and the
`AUTO_PWRON1` jumper.

With OUT wired to the BC-250's power button, pressing SW1 or the external button
also turns on Q2, pulling the button signal to ground. Leave OUT disconnected
to use the adapter for startup and automatic power-off only.

## Parts and fabrication

The [BOM](fab/bom.csv) lists quantities and footprints for one board.
The [TME parts list](fab/tme_order.csv) includes manufacturer part numbers,
cable parts and order quantities with spares. For bulk entry, use the
[TME Quick Buy list](fab/tme_quickbuy.txt).

| PCB parameter | Rev B |
|---|---|
| Board | 36 × 30 mm, 1.6 mm FR-4, two layers, 1 oz copper |
| Mounting | Two 3.2 mm holes for M3 screws, 30.3 mm centre to centre |
| Minimum track width and clearance | 0.2 mm |
| Vias | 0.8 mm diameter, 0.4 mm drill |
| Copper to board edge | 0.5 mm minimum |

Upload the [fabrication ZIP](fab/bc250_pson_adapter_gerbers.zip) to the board
manufacturer. At JLCPCB, select **Order Number (Specify Position)** for **Mark on PCB**.
The bottom silkscreen includes the `JLCJLCJLCJLC` placement marker.

## Design files

Open the [project](bc250_pson_adapter.kicad_pro) in KiCad 10. Keep the
[footprints](bc250_pson.pretty/), [3D models](bc250_pson.3dshapes/) and
[footprint library table](fp-lib-table) alongside the project.

| File | Links |
|---|---|
| Schematic | [KiCad](bc250_pson_adapter.kicad_sch) · [PDF](docs/schematic.pdf) · [PNG](docs/schematic.png) |
| PCB | [KiCad](bc250_pson_adapter.kicad_pcb) · [Top layout](docs/layout_top.png) · [Bottom layout](docs/layout_bottom.png) |
| Board views | [Top](docs/board_top.png) · [Bottom](docs/board_bottom.png) · [Side](docs/board_3d_side.png) · [Back](docs/board_3d_back.png) |
| Fabrication | [Individual Gerber and drill files](fab/gerbers/) |

The [rev A archive](archive/bc250_pson_adapter_40x40_revA.zip) contains the earlier
40 × 40 mm board and its assembly instructions. Rev A takes fan power from the
BC-250 header and mounts J1 with the latch toward the centre of the board.
