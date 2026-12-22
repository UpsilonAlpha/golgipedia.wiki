# Purification



## Lysis

Turn on cell disrupter chiller 10 mins before running.

1. Equilibrate cell disrupter with purification buffer
2. Add homogenized pellet and process at 35psi
3. Ensure all crude lysate is collected by adding purification buffer
4. Clean cell disrupter
5. Centrifuge crude lysate and collect supernatant
   
Perplasmic variant
- TODO


## Affinity chromatography

Use 1mL of resin per 10g of pellet.

Mix centrifuged lysate supernatant with affinity resin for 30mins to an hour.

Load resin/lysate mixture into column.

Wash with 2CV purification buffer.

Use 250uL bradford reagent to track protein concentration in wash.

Continue to wash until protein concentration is similar to blank.


Add the appropriate reagent to your purification buffer to make your elution buffer:
   IMAC - 500mM imidazole 
   GST - 20mM glutathione 
   MBP - 50mM maltose

Elute using 5mL of buffer per mL of resin.


Regeneration procedure (all resins):
1. 2CV Elution buffer
2. 2CV 6M guanidinium hydrochloride (contact time 1 hour)
3. 5CV H20
4. 5CV 80% ethanol
5. 5CV 20% ethanol
6. Store at 4C (for long term)

Talen resin regeneration buffer:
   20mM MES
   300mM NaCl
   pH 5


## Concentration

Amicon centrifugal filters

Make sure MW of your protein is at least 10kDa above the number on the filter!
Don't concentrate for more than 20 minutes at a time or you risk over-concentrating and precipitating your protein.

15mL Filters (fit inside 50mL falcons)
- Run at 4000xg
- Use a p200 to retrieve concentrated protein

0.5mL Filters (fit inside 2mL tubes)
- Run at 14000xg
- Invert into a fresh tube and spin at 1000xg to retrieve concentrated protein  


## Size exclusion


Basic running buffer
   1. 10mM TRIS
   2. 200mM NaCl
   3. 1mM TCEP
   4. Adjust to desired pH


Regular Cleaning
   1. Flip column upside down and reattach under flow
   2. 1CV 0.5M NaOH at 0.5mL/min
   3. 2CV buffer at 0.5mL/min


Non-polar Cleaning 
  1. 2CV 30% isopropanol
  2. 2CV MilliQ water
  3. 2CV 20% ethanol
  4. Store at 4C



Cytiva SEC naming scheme:
RESIN FRACTIONATION_RANGE INNER_DIAMETER/BED_HEIGHT

RESIN
Superdex - Dextran bound to agarose to make it stronger. Better for fine-grained chromatography.
Sephadex - Just crosslinked dextran. Better for fast separation and buffer exchange.

MW
75 (3-70kDa)
200 (10-600kDa)

INNER_DIAMETER/BED_HEIGHT
5/150 (5mm diameter, 150mm bed height)
10/300 (10mm diameter, 300mm bed height)