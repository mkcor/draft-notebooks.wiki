# Read movie

Assuming that you have unzipped `movie_07_animal_hemisphere_microscopy.DivX.zip` into `movie_07_animal_hemisphere_microscopy.avi` in the current working directory:

```py
import imageio.v3 as iio
import napari

path = './movie_07_animal_hemisphere_microscopy.avi'
vid = iio.imread(path)

viewer = napari.view_image(vid)
```

# Load dataset

After downloading the MATLAB Dataset, here is how you can convert it into a pandas DataFrame and/or a CSV file (frame-by-frame).

```py
import pandas as pd
import scipy.io as sio

# Load the mat file
mat_contents = sio.loadmat('~/zebrafish_animal_a.mat')  # returns a dictionary object
# Get the `embryo` array from the dictionary
embryo = mat_contents.get("embryo")

mat_contents.keys()
# dict_keys(['__header__', '__version__', '__globals__', 'embryo'])

# Get the the `embryo` array from the dictionary
embryo = mat_contents.get("embryo")

# The dataset consists of a single column containing 1456 rows.
# Each row is a specific time point, or frame.
embryo.shape 
# (1456, 1)

# Load the 32nd frame into a DataFrame.
df = pd.DataFrame(embryo[32][0])
df.shape
# (127, 17)

# Export 32nd frame as a csv file
df.to_csv("frame-32.csv", index=False)
```