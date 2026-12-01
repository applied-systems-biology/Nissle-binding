This is a JIPipe (https://jipipe.hki-jena.de/) workflow for the investigation of the interaction of the probiotic strain Escherichia coli Nissle to the fungal pathogen Candida albicans. The details of the study is outlined in 

Chamas A, Svensson CM, Maneira C, Sporniak M, Figge MT, Lackner G. Engineering Adhesion of the Probiotic Strain Escherichia coli Nissle to the Fungal Pathogen Candida albicans. ACS Synth Biol. 2024 Dec 20;13(12):4027-4039. doi: 10.1021/acssynbio.4c00466.

https://pubs.acs.org/asbcd6/article/13/12/4027/142091/Engineering-Adhesion-of-the-Probiotic-Strain

The release c1.0.0 is the snapshot of the code that was used in this publication. The Pipeline was developed in JIPipe 5.3.0 and have been successfully tested on the latest JIPipe version (6.0.0) as well.

For testing, unzip the Test Data.zip file and set the appropriate path in the initial Path node. 

The workflow assumes C. albicans (or other fungi) in the bright field channel and bacteria in the fluorescent channel. The workflow adapts to a variable number of focus planes to capture all the bacteria.
