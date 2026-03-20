## Cosmic Rays extracted from LSSTCam dark frames
For generating a cosmic ray library for imSim, cosmic rays (CRs) have been extracted from the 400 30.0s dark exposures in the 2026-01-03 LSSTCam calibration dataset (see [DM-53722](https://rubinobs.atlassian.net/browse/DM-53722)).  The [pipeline steps](../blob/main/pipelines/cosmicRayExtractor.yaml) consist of applying ISR to the dark exposures and then running the [`findCosmicRays`](https://github.com/lsst/pipe_tasks/blob/w.2026.12/python/lsst/pipe/tasks/repair.py#L226) function from the `lsst.meas.algorithms` package.  The PSF used for cosmic-ray detection is [the same as defined in the `cpDark` task](https://github.com/lsst/cp_pipe/blob/w.2026.12/python/lsst/cp/pipe/cpDark.py#L118) in `cp_pipe`.

Of the 189 science CCDs, 13 had significant regions where CRs were not extracted: the sensors at the 8 outermost corners showed "vignetting" (owing to the vignetting mask at the edge of the focal plane), and the other 5 had bad columns or noisy/bad amplifiers where the algorithm did not extract any CR footprints.  The 176 "good" CCDs had 7000-9000 CRs each.  I selected data from 10 CCDs at random, 4 ITL and 6 e2V devices, for inclusion in the cosmic ray library for imSim.

### Selected CCDs for the imSim library
Here are plots of the "footprints" of the selected CCDs.  The numbers next to the detector name in the plot titles are the numbers of CRs extracted for that CCD over the 400 exposures.
#### ITL
<img width="400" height="375" alt="R02_S00_8175" src="https://github.com/user-attachments/assets/225d33ab-ca76-4820-bf39-b58319f3f056" />
<img width="400" height="375" alt="R02_S20_7754" src="https://github.com/user-attachments/assets/797e5335-c4ef-4c89-850b-edbdb5c8d059" />
<img width="400" height="375" alt="R03_S01_8836" src="https://github.com/user-attachments/assets/b879247d-c94c-4ebb-8e7f-0da502a11017" />
<img width="400" height="375" alt="R43_S02_8705" src="https://github.com/user-attachments/assets/2a8d9322-8b4a-438e-88c5-a28febaad132" />

#### e2V
<img width="400" height="375" alt="R12_S00_7565" src="https://github.com/user-attachments/assets/d4c591e1-530f-43ff-9500-ed1e2ce432f6" />
<img width="400" height="375" alt="R13_S00_7815" src="https://github.com/user-attachments/assets/0d39c6ee-6a29-4295-aa7b-af34bde53496" />
<img width="400" height="375" alt="R21_S11_7152" src="https://github.com/user-attachments/assets/0cf2cbfc-8842-4724-b734-e877808dea59" />
<img width="400" height="375" alt="R21_S20_7306" src="https://github.com/user-attachments/assets/3f346399-cbae-45d7-affb-333f733f54d9" />
<img width="400" height="375" alt="R30_S22_7377" src="https://github.com/user-attachments/assets/0956e68e-a217-4d98-8490-c639d76e0cda" />
<img width="400" height="375" alt="R32_S02_7574" src="https://github.com/user-attachments/assets/f5f685b9-54fb-4844-816d-824a87b85d93" />

### Creating the imSim library file
The extraction pipeline creates panda data frames with the pixel data for each cosmic ray, i.e., pixel locations and electrons in each pixel.  The [`convert_pd_to_fits.py`](../blob/main/bin.src/convert_pd_to_fits.py) converts these files to the FITS file format used by imSim.

Running that script on those 10 datasets resulted in a cosmic ray library with 78259 objects.  The previous library, [`imSim/data/cosmic_rays_itl_2017.fits.gz`](https://github.com/LSSTDESC/imSim/blob/main/data/cosmic_rays_itl_2017.fits.gz) has 1764 objects.

#### Comparison of `LSSTCam_20260103` with `itl_2017`
Here are cosmic ray simulations for 1500 second exposures using imSim for `R22_S11` with just the cosmic rays rendered for each library. The simulations based on the new `LSSTCam_20260103` data are on the left, and the older `itl_2017`-based simulation is on the right.

<img width="1600" alt="LSSTCam_20260103_vs_itl_2017" src="https://github.com/user-attachments/assets/50cf3262-d193-4787-baca-27fe27f609ec" />

The `itl_2027` CRs were extracted from individual amplifiers, so the longest tracks in the old data are significantly shorter than the ones available in the new library.