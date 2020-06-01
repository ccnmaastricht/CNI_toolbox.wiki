In the population receptive field mapping approach to retinotopy, receptive fields are formalized as parametric models (e.g. isotropic Gaussian). The parameters for each voxel are fit such that a BOLD signal predicted from moving a stimulus (according to the stimulation protocol of the retinotopy experiment) across the receptive field (RF) model matches the BOLD observed for that voxel. In the `pRF` tool provided in the CNI toolbox, a grid search is used to find the best parameters for all voxels in an isotropic 2D Gaussian model. After linear encoding of the stimulus using this model, compressive spatial summation may be applied.

### The grid
The three parameters fit by the tool are the location of the RF (in Cartesian coordinates) and its size. However, the grid does not explore a set of size values. Rather it exploits that RF sizes are linearly related to eccentricity and explores a range of slopes for the size-eccentricity relationship. This effectively allows for exploration of a greater range of receptive field sizes. In terms of RF location, the visual field is split into a circular grid points, whose density decays exponentially with eccentricity. Close to the fovea, the grid is thus denser than in the periphery, thus taking cortical magnification into account. It is, however, also possible with the `pRF` tool to generate a linear grid of RF locations.

### Instantiation
The tool needs to be instantiated with a number of parameters:
* f_sampling - sampling frequency of data acquisition (1 / TR)
* r_stimulus - stimulus width and height (square image)
* n_samples  - number of samples (functional volumes)
* n_rows     - number of rows    (1st volumetric dimension of 4D data tensor)
* n_cols     - number of columns (2nd volumetric dimension of 4D data tensor) 
* n_slices   - number of rows    (3rd volumetric dimension of 4D data tensor)
 
```Matlab
parameters.f_sampling = sampling_frequency;
parameters.r_stimulus = stimulus_resolution;
[parameters.n_samples,...
    parameters.n_rows,...
    parameters.n_cols,...
    parameters.n_slices] = size(data);
pea = PEA(parameters);
```

### Usage


