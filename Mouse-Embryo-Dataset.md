# Load Dataset

There are 4 mouse embryos in the [IDR database](https://github.com/IDR/idr0044-mcdole-tardislightsheet/blob/1bb5d338bce58d4f77d334eef120ea50ae0479b3/experimentA/idr0044-experimentA-filePaths.tsv).

As per the information available on [this github page](https://github.com/IDR/idr0044-mcdole-tardislightsheet/blob/1bb5d338bce58d4f77d334eef120ea50ae0479b3/experimentA/idr0044-experimentA-filePaths.tsv), the file path of each embryo within the dataset is given below:

![data-file-paths](https://github.com/mkcor/draft-notebooks/blob/main/figs/data-file-paths.png)

The time points (or, number of folders) in the image sequence of each embryo are:

- Embryo1: 0-531
- Embryo2: 0-285
- Embryo3: 0-350
- Embryo4: 0-265

We have chosen to work on the image data for Embryo2. First, we download this folder into our local machine using the instructions provided [here](https://idr.openmicroscopy.org/about/download.html).

Within the folder of each time-point are 4 KLB files.
For example, the folder for frame 184 of Embryo2 at location `/20180926ftp/140813/Mmu_E1_CAGTAG1.TM000184_timeFused_blending` looks like this:

![frame-184](https://github.com/mkcor/draft-notebooks/blob/main/figs/frame-184.png)

The script to read the X-Y projection for frame 184 of Embryo2 and save it as a file using NumPy is:

```py
import numpy as np
import pyklb as klb
frame = klb.readfull('~/Mmu_E1_CAGTAG1.TM000184_timeFused_blending/SPM00_TM000184_CM00_CM01_CHN00.fusedStack_xyProjection.corrected.shifted.klb')
np.save('frame_184', frame)
```

# Look up Segmented Data

Ananya read through https://www.janelia.org/janelia-mouse-atlas and found the segmented dataset at: https://figshare.com/s/cb886c95fa6fd1a7f6da For our current purposes, we consider it as a ground truth.
 
Downloading it results in a 258MB archive, `Data_S1L_EmbryoBAnnotatedTracks.zip`.

```bash
$ unzip Data_S1L_EmbryoBAnnotatedTracks.zip 
Archive:  Data_S1L_EmbryoBAnnotatedTracks.zip
   creating: Data_S1L_EmbryoBAnnotatedTracks/
  inflating: Data_S1L_EmbryoBAnnotatedTracks/Data_S1L.csv  
  inflating: Data_S1L_EmbryoBAnnotatedTracks/Readme.pdf
$ cd Data_S1L_EmbryoBAnnotatedTracks
$ wc -l Data_S1L.csv
6583715 Data_S1L.csv
$ head Data_S1L.csv 
cell_id, m_id,x r,y r,z r,x r+,y r+,z r+,x NL,y NL,z NL,label,t,dx,dy,dz,speed
5460363,-1,1480.4,614.6,2209.0,1480.4,614.6,2209.0,1548.0,681.8,2270.8,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460364,-1,1483.9,634.8,2210.5,1483.9,634.8,2210.5,1547.7,700.1,2272.5,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460365,-1,1486.5,634.3,2210.5,1486.5,634.3,2210.5,1550.0,700.1,2272.9,2,64,-1.00000,-1.00000,-1.00000,-1.00000
5460366,-1,1494.8,627.3,2204.9,1494.8,627.3,2204.9,1559.0,694.1,2268.6,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460367,-1,1480.0,628.9,2228.3,1480.0,628.9,2228.3,1547.7,700.8,2291.5,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460368,-1,1486.0,630.9,2194.0,1486.0,630.9,2194.0,1549.3,693.1,2255.7,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460369,-1,1477.5,631.4,2200.1,1477.5,631.4,2200.1,1540.4,692.9,2258.9,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460370,-1,1482.3,642.0,2205.7,1482.3,642.0,2205.7,1545.4,705.5,2266.9,-1,64,-1.00000,-1.00000,-1.00000,-1.00000
5460371,-1,1502.4,621.7,2215.2,1502.4,621.7,2215.2,1569.0,694.9,2281.5,2,64,-1.00000,-1.00000,-1.00000,-1.00000
```