# Binding Assays


## Pulldowns

Do all experiments on ice. Detergent can be used to reduce nonspecific binding.

### Pulldowns

1. Make up tagged proteins to a final concentration of 1uM and untagged protein in slight molar excess (e.g. 1.5uM) in 1mL of buffer.
2. Incubate for 20-30 mins in the cold room with rotation.
3. Centrifuge for 10 mins at top speed to remove precipitates.
4. Add clarified protein to 50uL of fresh 50% resin slurry
5. Incubate rotating for another 20-30 mins with rotation.
6. Spin at 5000 rpm for 30 secs and pipette off supernatant.
7. Add 1mL buffer and repeat 4x
8. Spin at full speed for 30 secs to pull off any remaining buffer. Dry if possible.
9. Run [SDS-PAGE](Gels#sds-page) or [Western Blot](Gels#western-blot)
    

## ITC

Terminology:
Ligand - The protein in the syringe being injected
Analyte - The protein in the cell

1. Prepare at least 200uL of ligand at 100uM-500uM and 1mL of analyte at 10uM-50uM both in an identical buffer (you want ligand to be 10x-20x more concentrated than analyte - it's always good to have extra!)
2. Centrifuge proteins at max speed for at least 10 mins to remove precipitates.
3. (Optional) Degas protein under vaccuum for 10 mins to reduce bubbles.
4. Rinse cell 3x with your buffer
5. Aspirate 350uL of your analyte and use the lamp to check for bubbles - if any are present, flick until bubbles are removed
6. Insert syringe such that it touches the bottom of the cell, lift very slightly and inject 300uL in one smooth motion, then slowly remove syringe from the cell.

#TODO

7. Load ligand into syringe, ensure no air bubbles are present
8. Run protocol

## BLI

Terminology:
Ligand - The protein immobilised to the sensor tip (typically his or strep tagged, depending on the sensor plate you are using)
Analyte - The protein that will be binding to the ligand (typically untagged)


### Method Design

1. Your method needs to be set up in the Octet BLI discovery software. Assays are done in 96-well plates, and each well requires a minimum of 200uL - however it is best to make up each well to 220uL in case of evaporation.

2. Each run requires an uncoated reference sensor to control for nonspecific binding to the sensor surface. This sensor can be reused between runs if nothing is bound/degraded.
   
3. Each immobilized ligand you are testing also requires one row of buffer-only reference samples to control for buffer interactions with the ligand.

4. Loading wells with 10-50ug/mL of ligand is required for each coated sensor. This sensor can be reused if you are testing the same ligand across runs and if nothing is bound or degraded. These sensors may also be stripped and regenerated, depending on the type.
   
5. All analytes require a baseline step before and a dissociation step after, thus each row of a 96-well plate can accomodate up 5 dilutions without reusing wells. Analyte dilutions should range from 0.1-10 times your expected KD, going from lowest to highest.

### Running

5. Hydration - New sensors need to be hydrated in buffer 10 minutes before use.
   
6. Baseline - This allows you to know the starting shift before loading.

7. Loading - Aim for a shift of at least 0.5nm-1nm so there is adequate resolution for detecting binding, but be careful not to oversaturate the sensor.

8. Quenching - This step is only required for covalently bound ligands.

9. Baseline - A new baseline in a well containing fresh buffer is required before each new step to control for small differences in the ligand and sensor over time.
   
10. Association - The time required will vary slightly depending on your ligand and/or analyte.

11. Dissociation - The time required will vary greatly depending on your ligand and/or analyte. The well used to collect your baseline can be reused for dissociation.
    
12. Repeat steps 9-11 for each dilution of your analyte, going from the lowest to the highest concentration.

### Analysis

14.  Open project folder in Octet Analysis Studio Software and click "Kinetic Analysis"

15.  In the "Preprocessed Data" tab, in the "Reference Sensor" section, select and right click your uncoated reference sensor and your ligand sensors, excluding the buffer-only control. Then click "Subtract Reference in Selected Sensors" followed by "In Column" to subtract the uncoated reference from your data.

16. In the "Reference Sample" section, select the rows containing your ligand sensors, excluding the control. Then click "Subtract Reference in Selected Wells" followed by "In Column" to subtract the buffer-only reference from your data. 

17. In the "Data Correction" tab select Savitzky-Golay filtering

18. The "Kinetic Analysis" tab will now contain a global fit, alongside your predicted Kd and Kd error - here samples can be evaluated, and unreliable samples can be excluded.