# siRNA Transfection in 96-well format — Team 5

## The protocol being automated

Lipid-based siRNA transfection of adherent cells in a 96-well plate. The client's 12-well protocol scaled down by ten, at her suggestion. At that scale the recipe needs 0.2 µL of siRNA and 0.2 µL of Lipofectamine per well, and no pipette on the robot can measure either. Working with the client, we start from a 10 µM working stock (diluted by tenfold from 100 µM) and prepare each condition in bulk rather than well by well: 2 µL drawn into 100 µL of Opti-MEM, with the Lipofectamine-Opti-MEM mix prepared once for the whole plate in 1.5 mL tubes. Each cell well ends up at roughly 16 nM siRNA. Those two choices shape most of what follows. The volumes below are the defaults: 12 siRNAs, 3 replicate wells each, all three controls, medium change on.

The user interacts with the code through the Opentron app interface to control experimental parameters, such as the number of siRNA conditions they want to transfect cells with, the number of replicates, types of controls, and incubation time. The code adapts to the user's choices, such as the cell plate destination wells and the numbers of mixing tubes and waste reservoirs, enabling flexible, high-throughput transfection. The code can also be quickly adapted to match different types of labware. Liquid volumes are calculated throughout the run to determine pipetting location.

1. **Medium**
   - Cells arrive in 100 µL
   - Users can either opt to change or not change the medium with the Opentron

2. **siRNA arms**: one prep-plate well per condition
   - 100 µL Opti-MEM dispensed first
   - 2.0 µL siRNA dispensed underneath its surface
   - Mixed: two fast strokes, then one slow one
   - siRNA stocks held at 10 °C on the Temperature Module throughout

3. **Lipid master mix**: one dilution of Lipofectamine shared by every condition
   - Each condition needs 102 µL of mix, of which 2.0 µL is neat lipid reagent
   - Made in two 1.5 mL tubes, seven conditions each (twelve is the most one tube holds)
   - Each tube: 819.7 µL Opti-MEM + 16.4 µL neat Lipofectamine = 836 µL
   - That 836 µL is 15% more than seven conditions strictly need, plus 15 µL that no tip can reach from the bottom of a tube
   - Mixed, then left to stand 5 min at room temperature

4. **Complex formation**: the two arms combined 1:1 in each prep well
   - 102 µL of master mix added to each 102 µL arm → 204 µL of complex
   - Mixed gently: this is the only mix that can shear what it is mixing

5. **Incubation**: 20 min at room temperature for the complexes to form

6. **Delivery**: complex added to the cells, a fresh tip for every well
   - 20 µL per well, drawn from the floor of the prep well
   - Released with the tip 3 mm above the well floor, inside the medium
   - 3 replicate wells per condition; 42 wells dosed, 3 left un-transfected

Controls, each switchable in the App: scrambled siRNA (sequence specificity), reagent-only (Lipofectamine toxicity), un-transfected (baseline, medium change only).

**Not automated**: cell plating, the post-transfection medium change at ~16 h, and the 24-96 h incubation.

---

## Pseudo-code

The code is in eight parts. Parts 1-7 decide and check everything, while part 8 is the part that moves the Opentron. The numbering here corresponds to numbering of the headings in the code.

### Part 1: Settings

```
Defining:
    Labware names and deck slots, and where each liquid sits
    Tip heights   (how far above a floor, below a surface, above a rim)
    Volumes       (the per-well recipe and batch size, excess, dead
                   volumes, vessel caps, pipette min/max)
    Flow rates and mix rates
    Run options   (chilling temperature)
```

### Part 2: Ask the user

```
Ask (in the Opentrons App, before the run):
    Number of siRNAs and replicates
    Lipid stand time and complex incubation time
    Changing the cell media before the run
    Different controls to include
```

### Part 3: Deck

```
Put each labware in its slot and attach both pipettes
Chill the siRNA block to 10 °C
Keep the lipid tubes on a second rack at room temperature
Measure each well's floor area from the labware definition
```

### Part 4: Plan

```
List the conditions: one per siRNA, plus each control chosen

Give every condition a prep well and its replicate cell wells:
    if they all fit across the plate, use one column each
    if not, work down the rows in blocks of eight

Work out the volumes from the recipe:
    one arm       = ten wells' worth of siRNA and Opti-MEM
    one complex   = two arms, combined in the prep well
    master mix    = one lipid arm for every condition, split across
                    as many tubes as a 1.5 mL tube allows
    medium change = a fixed amount off and the same amount back

Work out what the user must load into every tube and channel

Start a record of how much liquid is in each vessel
// the robot cannot see liquid: it only knows what it put there,
// and every tip height later is worked out from this record
```

### Part 5: Preflight / check the plan

```
Test the whole plan: volumes vs pipette limits, vessels, supplies,
                     tips, timing
If anything fails, stop and print every problem with its fix
// optional for the robot, essential for the cells
```

### Part 6: Print the loading sheet

```
Print what to load where, the plate map, and the tip count
// these numbers change with every run, so the user loads from this
```

### Part 7: Decide how each action is done

```
8 actions, written once here and used repeatedly in Part 8:

    travel                     rise to a safe height only when moving between labware
    pick up and discard tip    via safe height? what height never over the deck? but when u do it like goes thru the slots wdym
    draw                       aspirate slowly at the liquid surface, pause, then
                               touch the tip off on the wall
    dispense                   under the surface for accuracy, or inside the rim
                               when the tip has to stay clean
    bulk                       move medium or Opti-MEM from reservoir, taking the first channel with enough left
    mix                        two fast strokes then one slow one; gentler for complexes
    change medium  for each column: drain to waste, then refill

// Part 8 reads as a protocol because all the technique sits here
```

### Part 8: Run

```
0  If the user asked for a medium change: CHANGE MEDIUM

1  Make the siRNA arms:
     a  Opti-MEM into every prep well            (one tip for all)
     b  siRNA dispensed under its surface        (fresh tip each)
     c  mix each arm                             (fresh tip each)
     // Opti-MEM first: 2 µL will not leave a dry tip onto dry plastic

2  Opti-MEM into the master-mix tubes            (one tip for all)

3  Neat Lipofectamine into the master mix, mix it, let it stand

4  Master mix into every prep well, mix gently   (fresh tip each)
     // the complexes now exist

5  Wait the incubation

6  20 µL of complex into every cell well         (fresh tip each)
     // the tip enters the medium but never reaches the cells

Switch the Temperature Module off and print a summary
```
