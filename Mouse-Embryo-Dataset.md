# Load and Explore Dataset:
There are 4 mouse embryos in the [IDR database](https://github.com/IDR/idr0044-mcdole-tardislightsheet/blob/1bb5d338bce58d4f77d334eef120ea50ae0479b3/experimentA/idr0044-experimentA-filePaths.tsv).

As per the information available on [this github page](https://github.com/IDR/idr0044-mcdole-tardislightsheet/blob/1bb5d338bce58d4f77d334eef120ea50ae0479b3/experimentA/idr0044-experimentA-filePaths.tsv), the file path of each embryo within the dataset is given below:

<img width="792" alt="Screenshot 2023-07-24 at 11 19 14 AM" src="https://github.com/mkcor/draft-notebooks/assets/95476298/0cee72c6-2f40-4d6f-96e9-2f8c95e030ea">

The time points (or, number of folders) in the image sequence of each embryo are:
* Embryo1: 0-531
* Embryo2: 0-285
* Embryo3: 0-350
* Embryo4: 0-265

We have chosen to work on the image data for Embryo2. First, we download this folder into our local machine using the instructions provided [here](https://idr.openmicroscopy.org/about/download.html).

Within the folder of each time-point are 4 KLB files. 
For example, the folder for frame 184 of Embryo2 at location `/20180926ftp/140813/Mmu_E1_CAGTAG1.TM000184_timeFused_blending` looks like this:


<img width="588" alt="Screenshot 2023-07-24 at 11 37 55 AM" src="https://github.com/mkcor/draft-notebooks/assets/95476298/9014ca23-f6ee-4129-a123-ff733bbcea40">

The script to read the X-Y projection for frame 184 of Embryo2 and save it as a file using NumPy is:
```py
import numpy as np
import pyklb as klb
frame = klb.readfull('~/Mmu_E1_CAGTAG1.TM000184_timeFused_blending/SPM00_TM000184_CM00_CM01_CHN00.fusedStack_xyProjection.corrected.shifted.klb')
np.save('frame_184', frame)
```

