# Conversion of Thermostability landscape CSV data files into heatmap PDF visualizations
## How this is done in the main Custom Google colab notebook and in a reduced form in export sections of method-specific notebooks
### Heatmap visualization

The heat-map visualization was introduced in the ThermoMPNN paper and is very convenient to spot tendencies, potential important sites for the follow-up and is very useful to immediately see method biases and artifacts.
Given that the field of mutation thermostability prediction methods is still in the early stage of development, individual prediction are relatively (and often absolutely) useless and it is very important to have a full landscape output from any such computational method, "to see a forest behind the trees".

![landscape heatmap](/images/1EY0_ThermoMPMM_landscape_heatmap_EDRKHQNTSGACVILMFYWP.png)

Unfortunately, most later papers and their online servers do not provide an easy way to get a full landscape raw data and do not have such convenient visualizations. This github repository aims to change it and this folder focuses on the heat-map visualization part when the raw data is already available in a universal ThermoMPNN-style CSV format.

The overall output is slightly improved by changing the amino acid order from QENHDRKTSAGMCLVIWYFP to EDRKHQNTSGACMLIVWYFP, adding the wild-type (parent) sequence string and single-letter WT amino acid marks in the heatmap.

Further, I have added an option to add secondary structure and 



### Reference values for Relative Surface Accessibility (RSA) of amino acids in the protein structure

Text....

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
