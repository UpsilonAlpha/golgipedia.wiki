# Gels

## SDS-PAGE

A very frequently used technique.

Buffers:
MES (Bis-Tris) for proteins < 50kda
MOPS (Bis-Tris) for proteins > 50kda
Tris-Glycine for general use

Pre-cast gels are sourced from (#TODO)

Gel tanks are from (#TODO)


### Coomassie staining

Default stain:
0.25% Coomassie 
45% methanol
10% acetic acid
45% water

No methanol stain:
80mg/L coomassie
35mM HCL
10% acetic acid

(simply don't add coomassie for the corresponding destain)

## Native PAGE

Typically used to detect GFP in gel, no boiling, short runtime in SDS.

## Western Blot

Western blots can be highly sensitive. Ensure all containers and equipment are clean beforehand. All solutions used are sewerable.

Following [SDS-PAGE](#sds-page) (DON'T STAIN YOUR GEL) transferred to a nitrocellulose or PVDF membrane using the Biorad wet-transfer system then stained using specific primary and secondary antibodies.

Reagents required:

1. SDS-PAGE gel
2. Transfer buffer (25mM TRIS, 192mM Glycine, 20% Methanol)
3. Blocking buffer (5% skim milk thoroughly dissolved in PBS with either 0.5% TWEEN-2 or 0.1% TritonX-100 detergent)
4. Stripping buffer (optional - 1M pH8 TRIS, 100mM betamercaptoethanol, 10% SDS)

Protocol
1. Cut one piece of membrane slightly larer than the size of the gel and wet it with transfer buffer. Use clean gloves and scissors, only touching membrane around the edges. (For PVDF membranes prewet in 100% methanol for 10 mins before equilibrating in transfer buffer)
   
2. Cut 4-6 pieces of Whatman filter paper slightly larger than the mmbrane and prewet in transfer buffer
   
3. Construct a sandwich with filter paper, membrane, gel, then filter paper. Soak fibre pads paralell to the sandwich with transfer buffer and assemble.

4. Transfer at the correct power temperature and time which is.. TODO

5. Reactivate membrane by incubating in 100% methanol for 2 seconds and MilliQ water for 2 seconds. Then gently rock with blocking buffer for at least 1 hour at room temperature or overnight at 4 degrees to block nonspecific binding.

6. Wash membrane in blocking buffer 3-5 times, rocking for 10 minutes each time and drain off final wash
   
7. Add primary antibody dissolved in blocking buffer at the correct ratio (check supplier's instructions)

8. Repeat step 6 and add secondary antibody dissolved in blocking buffer at the correct ratio commonly used antibodies are listed below:

| Primary | Primary ratio | Secondary | Secondary ratio |
|---------|---------------|-----------|-----------------|
| GFP     | 1:5000        | Rabbit    | 1:1000          |
| mCherry | 1:3000        |           |                 |
| Myc     | 1:2000        |           |                 |
| FLAG    | 1:1000        |           |                 |
| rab 9a  | 1:1000        |           |                 |
| GAPDH   | 1:1000        |           |                 |
| Bip     | 1:1000        |           |                 |

9. Develop western blot using the appropriate detection system

GFP:
TODO

Horseradish peroxidase ThermoFischer:
TODO

10. Blots can be stripped and reprobed if necessary by covering blot in stripping buffer, microwaving for 30 seconds and rocking for 20-30 minutes. Rinse thoroughly in MilliQ and soak for at least an hour before repeating western blot protocol.


## DNA gels

See [[Cloning]]

1% agarose >500bp
2% agarose <50bp

TODO