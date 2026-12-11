# Case Study: 17.6 kW Residential Solar and Storage System

17.6 kilowatts DC of solar, an EG4 18kPV hybrid inverter, and a 14 kilowatt-hour lithium iron phosphate battery bank. I built this private installation at a family residence in North Texas from the supplier’s one-line diagram. It uses the grid and is set up for zero export.

## How I document work for the next person

Write down the constraints, the decisions, and the reasons for them. Build to those notes. Label what was verified and make clear where estimates went unrecorded. Leave instructions the next person can use to run the system on their own. The same steps help teams run AI workflows on their own.

## The problem

The system had to keep essential loads running during outages and cut daytime grid purchases when the sun was out. It had to stay connected to the grid and never export power. That requirement ruled out the simplest grid-tied setups and shaped every other build choice.

Service and documentation mattered just as much.

- Keep the system serviceable by one person with ordinary tools.
- Document the system well enough that a future owner or electrician can understand it without me in the room.

## Build choices and why

**Hybrid inverter, grid-interactive, zero export.** The EG4 18kPV is rated at 12 kilowatts AC output. It manages solar input, battery charging and discharging, and the grid connection in one unit. The inverter uses the grid for backup and battery charging when needed. The zero-export setting keeps the system from sending power onto utility lines and is what lets the system operate safely without an export agreement. The system is a grid-interactive hybrid because it uses the grid alongside solar and battery power without exporting.

**Lithium iron phosphate battery bank.** I chose LiFePO4 for cycle life, thermal stability, and tolerance for deep daily discharge. This bank cycles every day. Cycle life drives lifetime cost for that use, and LiFePO4 came out well ahead of other lithium chemistries and lead-acid in that comparison.

**Installed battery bank specifications.** Following the supplier's one-line diagram, the installed bank is 14 kilowatt-hours at 48 volts and 280 amp-hours. That installed storage capacity carries essential household loads through evening use and short grid outages, with the hybrid inverter recharging the bank when solar generation returns.

**Installed array specifications.** Following the supplier's one-line diagram, the installed array is 17.6 kilowatts DC. It has 47 modules rated at 375 watts each, with 24 on the ground and 23 on the roof. Paired with the 12 kilowatt AC hybrid inverter, the array serves daytime household loads and recharges the 14 kilowatt-hour battery bank under zero-export control.

## The build

I used the supplier’s one-line diagram for the array layout, inverter configuration, battery bank assembly and wiring, and the zero-export settings that govern how the equipment works together.

On every technical project, I write down each decision and why I made it, then build to the notes. When something changed in the field, I updated the notes the same day so they matched what I built.

## What it does day to day

- On a normal sunny day, solar runs the home first and charges the bank with the surplus. The grid idles as a backstop.
- In the evening and overnight, the home draws from the bank, reducing grid purchases.
- During a grid outage, the inverter islands the backed-up loads and runs them from panels and battery. The grid connection contributes nothing until service returns, and the system never exports, in any mode.
- Charging can also come from the grid when weather threatens and the bank needs topping off before a storm.

I left out the measured daily production and outage records. This write-up gives no estimates for either.

## Lessons

1. **Decide what the system has to do.** Zero export initially sounded limiting. It eliminated problems tied to sending power to the utility and made me decide what the system needed to cover.
2. **Start with what has to stay on.** When evaluating an off-the-shelf kit, use the essential loads during an outage to check battery capacity and panel output against what the household needs.
3. **Write it down while you build.** Keep a record the next owner or electrician can work from. If I’m the only one who understands the system, the next person has to figure it out on their own.
