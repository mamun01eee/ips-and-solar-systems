<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

# IPS and Solar Systems

### Backup power: IPS, hybrid solar, solar street light and DC control supply

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

## Overview

Backup power systems end to end: solar panel and battery on the input side, charge controller and inverter in the middle, protected household loads on the output. Covers IPS and solar power systems, hybrid solar IPS, solar street light, and substation battery and DC control supply.

## FIG. 17: IPS & Solar Power Systems

![IPS & Solar Power Systems diagram](diagrams/fig-17-ips-and-solar-power-systems.svg)

Backup-power work covering the full chain: solar panel and battery on the input side, inverter in the middle, household loads on the output: wired, protected and tested as one system. Charging and discharging are separate steps, never at the same moment on the same wire.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Solar Panel | DC IN | PV array feeds DC into the controller through protected, fused leads. |
| Controller / Inverter | MPPT CHARGE + CONVERT | MPPT charge controller charges the battery; the inverter converts DC to 230 V AC for the loads. |
| Battery | BRANCH, FUSED | Battery bank on a fused branch: charging and discharging are separate steps, never at the same moment. |
| Loads | 230 V AC | Essential household loads on the protected output, separated from heavy loads and tested under load. |

### Sequence and checks

- **Full chain:** solar panel and grid input, charge controller / inverter, battery bank, changeover, protected household load wiring.
- **Battery side:** charging voltage and current set for the battery type, fused leads, low-battery cut-off.
- **Changeover:** grid and IPS outputs interlocked so the inverter can never back-feed the grid.
- **Load check:** essential loads separated from heavy loads, output tested under load.

**Tags:** Solar, IPS / Inverter, Battery, Load wiring

## FIG. 19: Hybrid Solar IPS System

![Hybrid Solar IPS System diagram](diagrams/fig-19-hybrid-solar-ips-system.svg)

Solar charges by day, battery carries the night, grid tops up when needed. Each inverter port is separate: PV in, battery bidirectional, AC out through the DB, grid in through changeover with anti-backfeed.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Solar Panel | PV PORT · DC BREAKER + SPD | Array through DC protection to the PV port; frame earthed. |
| Hybrid Inverter | FOUR PORTS | PV, battery, AC output and grid ports kept separate and labelled. |
| Battery Bank | BIDIRECTIONAL · FUSED | Charges by day, discharges at night, stops at low-voltage disconnect to protect battery life. |
| Essential Loads | AC OUT VIA DB | Inverter AC output feeds loads through the distribution board protection. |
| Grid Input | CHANGEOVER · ANTI-BACKFEED | Grid charges when solar is short; the inverter can never feed back into the grid. |

### Sequence and checks

- **Day:** sun rays hit the panel, PV charges the battery and carries loads.
- **Night:** battery discharges through the inverter to essential loads.
- **Low battery:** discharge stops at LVD; grid charging takes over so backup is ready.
- **Protection:** DC breaker and SPD on PV, fused battery leads, earthing bonded.

## FIG. 22: Solar Street Light System

![Solar Street Light System diagram](diagrams/fig-22-solar-street-light-system.svg)

A complete off-grid light: PV panel charges a battery through a controller by day, the LED lamp runs dusk-to-dawn at night, pole earthed and protected.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| PV Panel | GENERATION | Panel sized for nightly load plus cloudy-day autonomy, tilted and facing the sun path. |
| Charge Controller | CONTROL | MPPT controller charges efficiently and switches the lamp on at dusk, off at dawn. |
| Battery | STORAGE | Battery stores daytime energy; depth of discharge limited to protect life. |
| LED Lamp | LOAD | LED luminaire chosen by lux requirement, not just watts. |
| Pole & Earthing | STRUCTURE | Pole foundation, cable protection and earthing against lightning and faults. |

### Sequence and checks

- **Sizing:** nightly watt-hours first, then panel and battery with autonomy days.
- **Protection:** fuse at battery, surge protection on panel and lamp lines.
- **Maintenance:** panel cleaning and battery health check keep output up.

**Tags:** Solar, Street lighting, Off-grid

## FIG. 09: Substation Battery & DC Control Supply

![Substation Battery & DC Control Supply diagram](diagrams/fig-09-substation-battery-and-dc-control-supply.svg)

Breakers and relays need power even when AC fails: battery bank and charger feed a DC distribution board for trip coils, relays and indication.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| AC Supply | CHARGER INPUT | Station AC feeds the battery charger; loss of AC raises an alarm, DC carries on. |
| Battery Charger | CHARGING | Charger keeps the bank on float charge and can boost after a discharge. |
| Battery Bank | STORED ENERGY | Series battery bank stores energy for tripping and control during AC failure. |
| DC Distribution | DC BOARD | DC board splits supply to each bay with its own MCB; polarity marked on every way. |
| Trip & Relay Loads | CONTROL LOADS | Trip coils, protection relays and indication lamps run from DC so protection works during a fault. |

### Sequence and checks

- **Why DC:** the fault that needs tripping often kills AC first: DC guarantees the trip.
- **Maintenance:** electrolyte level, terminal torque and float voltage checked on schedule.
- **Earth fault watch:** DC system insulation monitored; a first earth fault is found before it causes a false trip.

**Tags:** DC supply, Battery charger, Protection

## Related

- All 30 electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/abdullah-al-mamun-842561458
- Email: mamun01eee@gmail.com
