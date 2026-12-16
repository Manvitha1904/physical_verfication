# Physical Verification Using SKY130A PDK

## Project overview

This repository is a personal learning and implementation workspace for understanding the physical-verification stage of an open-source VLSI design flow using the SkyWater SKY130A process design kit (PDK). The exercises and reference material cover schematic capture, layout work, Design Rule Checking (DRC), netlist extraction, and Layout Versus Schematic (LVS) comparison.

> **Project status:** Reference workspace prepared. Before describing this as completed work, run the relevant tools yourself, verify each exercise, and add your own screenshots and results in the progress log. Existing files and outputs are retained as reference material and are not proof that you independently ran the flow.

## Main areas

| Folder | What it contains |
|---|---|
| `Lab1_inverter/` | Inverter schematic, layout, extracted netlist and LVS-related files |
| `Lab2_and/` | Standard-cell layout and verification-related files |
| `Lab3_drc/` | Sample layout files for studying DRC rules and violations |
| `Lab4_lvs/` | Netlists, scripts and comparison outputs for LVS exercises |
| `Resources/` | Reference figures and workshop learning resources |

## Tools and concepts

- SKY130A PDK
- Magic VLSI layout editor
- Xschem schematic capture
- Netgen LVS comparison
- ngspice circuit simulation
- DRC: checks layout geometry against process design rules
- LVS: checks whether the extracted layout netlist matches the schematic netlist

Tool versions and installation paths depend on the local environment. Configure the PDK and tool paths for your own machine before running scripts.

## Suggested workflow

1. Install and configure the SKY130A PDK and required EDA tools.
2. Open and understand the inverter schematic in Xschem.
3. Inspect or create the corresponding layout in Magic.
4. Extract the layout netlist.
5. Run DRC and review any reported violations.
6. Run LVS against the schematic netlist.
7. Save your own terminal logs, screenshots and notes in the relevant lab folder.

## Personal progress log

Update this section only after completing the work on your own system.

- [ ] Configure SKY130A PDK and EDA tools
- [ ] Recreate or independently inspect the inverter schematic
- [ ] Create/modify the inverter layout
- [ ] Run DRC and document the result
- [ ] Extract the layout netlist
- [ ] Run LVS and document whether the netlists match
- [ ] Complete the AND-gate exercise
- [ ] Study and resolve selected DRC examples
- [ ] Complete the LVS exercises
- [ ] Add original screenshots and a short explanation of issues solved

### My environment

- Name: _Add your name_
- Operating system: _Add OS and version_
- SKY130A PDK version/commit: _Add version_
- Magic version: _Add version_
- Xschem version: _Add version_
- Netgen version: _Add version_
- ngspice version: _Add version_

## Reference and attribution

This workspace is based on and contains material from the reference repository:

- Original repository: https://github.com/yathAg/Physical_Verification_SKY130A
- The original README and included workshop material describe a VSD physical-verification workshop. Please consult the original repository for its full context, contributor credits and applicable license information.
- This repository is an adapted personal study workspace. Keep the original attribution and applicable license notices when reusing or modifying the reference files.

## Before publishing

Replace the placeholders with your own environment details. Add only screenshots, logs and results that you generated. Explain any changes you make to the supplied designs and scripts. Do not claim that reference outputs are your own verification results.
