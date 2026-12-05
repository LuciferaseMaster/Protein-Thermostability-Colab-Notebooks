# Conversion of Thermostability landscape CSV data files into heatmap PDF visualizations
## How this is done in the main Custom Google colab notebook and in a reduced form in export sections of method-specific notebooks





| Amino acid | DSSP reference SASA (Å²) | FreeSASA ProtOr reference SASA (Å²) | DSSP difference (%) |
|:----------:|------------------------:|----------------------------------:|--------------------:|
| A | 104.7 | 108.76 | −3.7 |
| R | 244.2 | 238.17 | +2.5 |
| N | 154.0 | 145.01 | +6.2 |
| D | 152.7 | 142.76 | +7.0 |
| C | 130.6 | 132.20 | −1.2 |
| Q | 188.4 | 178.83 | +5.4 |
| E | 190.3 | 174.18 | +9.3 |
| G | 81.1 | 81.09 | ≈0.0 |
| H | 184.0 | 182.97 | +0.6 |
| I | 167.9 | 175.73 | −4.5 |
| L | 171.6 | 179.56 | −4.4 |
| K | 204.8 | 204.98 | −0.1 |
| M | 186.2 | 193.10 | −3.6 |
| F | 196.6 | 199.88 | −1.6 |
| P | 132.8 | 137.21 | −3.2 |
| S | 122.6 | 118.34 | +3.6 |
| T | 145.2 | 140.60 | +3.3 |
| W | 249.3 | 249.19 | ≈0.0 |
| Y | 222.6 | 214.19 | +3.9 |
| V | 144.7 | 151.97 | −4.8 |

Both reference sets describe the central residue in the same fixed, extended
Ala–X–Ala peptide structures. DSSP values were calculated using mkdssp 4.6.1;
FreeSASA values are the bundled ProtOr references from
[FreeSASA 2.1.2](https://github.com/mittinatten/freesasa/blob/2.1.2/src/classifier_protor.c).

Percentage difference = 100 × (DSSP − FreeSASA) / FreeSASA.
The mean absolute percentage difference across the 20 amino acids is 3.4%.

These are fixed-conformation reference areas, not Tien/Wilke conformational
maxima. Each reference set should be used with its matching SASA calculation.
