This is a JIPipe (https://jipipe.hki-jena.de/) workflow for the investigation of the interaction of the probiotic strain Escherichia coli Nissle to the fungal pathogen Candida albicans. The details of the study is outlined in 

Chamas A, Svensson CM, Maneira C, Sporniak M, Figge MT, Lackner G. Engineering Adhesion of the Probiotic Strain Escherichia coli Nissle to the Fungal Pathogen Candida albicans. ACS Synth Biol. 2024 Dec 20;13(12):4027-4039. doi: 10.1021/acssynbio.4c00466.

https://pubs.acs.org/asbcd6/article/13/12/4027/142091/Engineering-Adhesion-of-the-Probiotic-Strain

The release v1.0.2 is the snapshot of the code that was used in this publication. The Pipeline was developed in JIPipe 5.3.0 and have been successfully tested on the latest JIPipe version (6.0.0) as well.

For testing, unzip the Test data.zip file and set the appropriate path in the initial Path node. 

The input to the workflow are any multichannel microscopy images that can be loaded through Bio-Formats (https://www.openmicroscopy.org/bio-formats/). The workflow assumes C. albicans in the bright field channel and bacteria in the fluorescent channel. The workflow adapts to a variable number of focus planes to capture all the bacteria. The software were developed for C. albicans and E. coli Nissle, but with appropriate adaptation of the segmentation, the workflow should also be applicable for other filamentous fungi and other bacterial species.

The output is a table with the percent of the fungus in each image that is covered by bacteria. 

Manual evaluation of segmentation, overlay and all processing steps are available during cache updating of the workflow in JIPipe.

Warning: Any user should take care that different experimental or  microscopy settings can produce differences in the data that require changes to the workflow. Especially the segmentation of the hyphal structures is sensitive to the resolution of the images and the fungal species. For full details of the current microscopy, see doi: 10.1021/acssynbio.4c00466
