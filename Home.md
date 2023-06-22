# Read movie

Assuming that you have unzipped `movie_07_animal_hemisphere_microscopy.DivX.zip` into `movie_07_animal_hemisphere_microscopy.avi` in the current working directory:

```py
import imageio.v3 as iio
import napari

path = './movie_07_animal_hemisphere_microscopy.avi'
vid = iio.imread(path)

viewer = napari.view_image(vid)
```