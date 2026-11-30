# Case Study: 17.6 kW Residential Solar and Storage System

A residential system I built from the supplier's one-line diagram, installed at a family residence in North Texas: 17.6 kilowatts DC of solar, an EG4 18kPV hybrid inverter, and a 14 kilowatt-hour lithium iron phosphate battery bank, configured as a grid-interactive hybrid with zero export. A private residential installation.

## The problem

The goal was resilience without giving up the grid. The home needed to ride through utility outages with essential loads running, cut daytime grid purchases when the sun was available, and do it under a hard constraint: the system must never export power to the grid. Zero export rules out the simplest grid-tied configurations and shapes every other choice in the build.

Secondary goals mattered as much as the headline one:

- Keep the system serviceable by one person with ordinary tools.
- Document the system well enough that a future owner or electrician can understand it without me in the room.
- Keep rated equipment specifications clearly separated from unrecorded operating figures rather than estimating performance.

## Build choices and why

**Hybrid inverter, grid-interactive, zero export.** The EG4 18kPV is a hybrid inverter rated at 12 kilowatts AC output: it manages solar input, battery charge and discharge, and the grid connection in one unit. Configured for zero export, it uses the grid as a backstop and a charging source when needed, but it never pushes power back onto utility lines. That single setting is what makes the architecture safe to operate without an export agreement, and it is the reason the system is a hybrid rather than either a plain grid-tied array or a stand-alone build. It is not a stand-alone system: the grid connection is present and used, just never fed.

**Battery chemistry: lithium iron phosphate.** The bank is lithium iron phosphate (LiFePO4). The deciding factors were cycle life, thermal stability, and tolerance for deep daily discharge. For a bank that cycles every day rather than sitting in reserve for rare outages, cycle life dominates the lifetime cost math, and LiFePO4 wins that comparison against other lithium chemistries and against lead-acid by a wide margin.

**Installed battery bank specifications.** Following the supplier's one-line diagram, the installed bank is 14 kilowatt-hours at 48 volts and 280 amp-hours. That installed storage capacity carries essential household loads through evening use and short grid outages, with the hybrid inverter recharging the bank when solar generation returns.

**Installed array specifications.** Following the supplier's one-line diagram, the installed array is 17.6 kilowatts DC: 47 modules of 375 watts each, split between 24 ground-mounted modules and 23 roof-mounted modules. Paired with the 12 kilowatt AC hybrid inverter, the array serves daytime household loads and recharges the 14 kilowatt-hour battery bank under zero-export control.

## The build

I built the system from the supplier's one-line diagram: array layout, inverter configuration, battery bank assembly and wiring, and the zero-export settings that govern how the pieces interact. The build sequence followed the documentation habit I use in every technical project: decide, write the decision down with its reason, then build to the note. When a field change was necessary, the note changed the same day, so the written record and the physical system never drifted apart.

## What it does day to day

- On a normal sunny day, solar runs the home first and charges the bank with the surplus. The grid idles as a backstop.
- In the evening and overnight, the home draws from the bank, reducing grid purchases.
- During a grid outage, the inverter islands the backed-up loads and runs them from panels and battery. The grid connection contributes nothing until service returns, and the system never exports, in any mode.
- Charging can also come from the grid when weather threatens and the bank needs topping off before a storm.

Measured daily production and outage records are omitted here rather than estimated.

## Lessons

1. **Constraints shape the build.** Zero export sounded like a limitation. In practice it removed a whole class of utility interaction problems and forced clean decisions about what the system is for.
2. **Match storage to essential loads, not just panel wattage.** Evaluating an off-the-shelf kit from what must stay powered during an outage keeps battery capacity and array output aligned with real household needs.
3. **Documentation is part of the build, not an afterthought.** A system only I understand is a liability to everyone who touches it after me. The written record is what turns a personal project into an asset.
4. **Separate rated specs from unrecorded operating figures.** Nameplate capacities come directly from the equipment and the supplier's one-line diagram; when measured production or outage logs are not published, omitting them is better than guessing.

## Why this is in an AI adoption and enablement portfolio

The transferable skill is not solar. It is the pattern: take a system with real constraints, document decisions and the reasons behind them, build to the document, keep verified specifications distinct from unrecorded estimates, and write the whole thing so the next person can run it without the builder. That is the same pattern that makes AI workflows survive contact with a real team: explicit process, written rationale, honest boundaries, and handover-ready documentation.
