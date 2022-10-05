Prior to imaging, calibrated visibilities are averaged by 4 channels in frequency and to 8 second integration time.

Calculate the MeerKAT image size parameters
* cell size = FWHM of synthesized beam
* image size = FWHM of the primary beam of a uniformly illuminated antenna

```
Conversion factors:
1 [degree] = np.pi/180 [radians] = 60' [arcminutes] = 3600'' [arcseconds]
1 [radian] = (60*180)/np.pi = 3438' [arcminutes]
1 [radian] = (3600*180)/np.pi = 206265'' [arcseconds]
lambda = c/nu = 3e8 [m/s] / 1283.8955 [MHz] = 0.234 [m]

max(uvwave) - min(uvwave) = 32793 - 78 = 32715
FWHMsynthbeam = 3438/32715 = 0.1051' [arcminutes]

cell size <= 0.1051/4=0.03' (6.3/4=1.575'')

FOV: In order to image the entire PB and the first sidelobe we need an image field of view that is about three times larger
FWHMprimbeam = (1.02*3438)/(D/wavelen) = (1.02*3438)/(13.5/0.234) = 3506.76/57.69 = 61' [arcminutes]
3xFWHMprimbeam= 3*61' = 183' [arcminutes]
183'/0.03'= 6100 [pixels]
image size >= 8192 [pixels]
```

Prior to solving for self-calibration solutions we need to make an initial model of the target field include all of the sources present in the data (e.g., sources near the edge of the primary beam or in the first sidelobe)    
For the larger arrays, correction for wide field non-coplanar baseline effects is necessary.
Imagers handle wide-band deconvolution by separating the frequency band into sub-bands, finding clean components in the weighted-summed image of the subbands, fitting a polynomial vs. frequency to the clean components and subtracting these from the individual sub-bands.
Choose the number of subbands as a fraction of the bandwidth (at minimum fractional bandwidth of 0.1).
A smaller fractional bandwidth (or more sub-bands) may results in entire sub-bands having flagged data- due to some regions of the frequency domain being completely masked away.

```
msfile='1627186165_sdp_l0-3c39-cont.ms'
imsize=10000
cellsize='0.8arcsec'
```

Clean and insert model into MS
```
image_namebase='target-3c39-cont.standard.dirty'

tclean(vis=msfile, imagename=outname, specmode='mfs', imsize=imsize, cell=cellsize, stokes='I', niter=0, threshold='0.1mJy', deconvolver='hogbom', weighting='briggs', savemodel='modelcolumn', interactive=False, gain=0.1, robust=-1, pblimit=-1, gridder='standard', chanchunks=-1)
```

For wideband imaging, turn off primary beam mask (`pblimit<0`) and account for the w-term
```
Nwprojplane = (I_fov)/(FWHM_synthbeam)*(I_fov/1 rad) = (183’*60)/(0.1’*60) * (183’*60)/206265 = approx 98 planes
```
Set `wprojplanes=-1` so that it will be calculated internally in CASA
```
image_namebase='target-3c39-cont.widefield.dirty'

tclean(vis=msfile, imagename=outname, specmode='mfs', imsize=imsize, cell=cellsize, stokes='I', niter=0, threshold='0.1mJy', deconvolver='hogbom', weighting='briggs', savemodel='modelcolumn', interactive=False, gain=0.1, robust=-1, pblimit=-1, gridder='widefield', wprojplanes=-1, chanchunks=-1)
```



Self calibrate on the maser or continuum source after standard calibration in an attempt to improve SNR.

Image the continuum data of the spectral line observation to evaluate the dynamic range to detect weak lines.

Create a dirty image to get an idea of clean threshold to use
```


image_namebase='target-3c39-cont.dirty'
tclean(vis=msfile, imagename=image_namebase, specmode='mfs', imsize=imsize, cell=cellsize, stokes='I', threshold='0.0Jy', niter=0, gain=0.85, deconvolver='hogbom', interactive=False, weighting='briggs', robust=-1)

calstat=imstat(imagename=dirtyimage, stokes='I')
rms=calstat['rms'][0]
print('RMS in continuum image: '+str(rms))
peak=calstat['max'][0]
print('Peak in continuum image: '+str(peak))
print('Dynamic range in continuum image: '+str(peak/rms))
```

Use the results to set the clean threshold.
Resulting dirty image gives `SNR = 0.0008595574428378256 Jy`, set the clean threshold to 3 times the RMS value approx `3 mJy`

Select a signal free region in the image to estimate dynamic range
```
reg="box [[01:21:08.37606, +003.42.17.4379], [01:20:51.77674, +003.46.24.5274]]"
calstat=imstat(imagename=dirtyimage, stokes='I', region=reg)
rms=calstat['rms'][0]
print('RMS in continuum image: '+str(rms))

calstat=imstat(imagename=dirtyimage, stokes='I')
peak=calstat['max'][0]
print('Peak in continuum image: '+str(peak))
print('Dynamic range in continuum image: '+str(peak/rms))
```

Statistic over the continuum source gives an indication of brightness contribution of the source for comparison to the strength of the line
```
reg="box [[01:21:08.37606, +003.42.17.4379], [01:20:51.77674, +003.46.24.5274]]"
calstat=imstat(imagename=dirtyimage, stokes='I', region=reg)
rms=calstat['rms'][0]
print('RMS over continuum source: '+str(rms))
peak=calstat['max'][0]
print('Peak of continuum source: '+str(peak))
print('Dynamic range in continuum source region: '+str(peak/rms))
```
Gives RMS = 8 mJy, and peak flux = 0.2 Jy.

Create a continuum image after applying standard calibration results to get an indication of DR and if self calibration is needed.
View the source to see how well it imaged allowing CASA to follow its own head and also view residual and check that it is noise like and no residual flux remain that may indicate self calibration is needed to improve quality of the calibration.
```
image_namebase='target-3c39-cont.clean'
tclean(vis=msfile, imagename=image_namebase, specmode='mfs', imsize=imsize, cell=cellsize, stokes='I', threshold='0.0Jy', niter=20000, gain=0.85, deconvolver='hogbom', interactive=False, weighting='briggs', robust=-1)

viewer(image_namebase+'.image')
viewer(image_namebase+'.residual')
```

To improve calibration using self calibration follow a basic strategy of cleaning, applying gaincal, evaluating.
Once done, transfer the gain and amplitude calibration solutions to the full spectral dataset   
A couple typical cases in which selfcal can help improve the image of the target source:
* Extensive artifacts from the source of interest due to calibration errors
* Extensive artifacts from a background source due to direction-independent calibration errors

Creating the initial model
```
image_namebase='target-3c39-cont.model0'
tclean(vis=msfile, imagename=image_namebase, specmode='mfs', imsize=imsize, cell=cellsize, stokes='I', threshold='0.0Jy', niter=1000, gain=0.85, deconvolver='hogbom', interactive=True, weighting='briggs', robust=-1, savemodel='modelcolumn')
```

Inspecting the model visibilities
```
plotms(vis=msfile, xaxis='UVwave', yaxis='amp', ydatacolumn='model', avgchannel='32768', avgtime='13734')
```

Solving self calibration gain table.
Use the model that we just created above and compare it to the data in order to create a table of corrections to apply to the data.    
Create initial self-calibration table and inspect results
```
gaincal(vis=msfile, caltable='selfcal_gain.G0', solint='int', calmode='p', gaintype='G', minsnr=0)
plotms(vis='selfcal_gain.G0', xaxis='time', yaxis='phase', iteraxis='antenna', gridrows=3, gridcols=3, coloraxis='corr')
```
We can combine polarizations to improve the solution signal-to-noise ratio, if we observed that the solutions for the two polarizations were very similar, add combine='spw'.
To inspect if this is true, inspect solutions coloured by SPW
```
plotms(vis='selfcal_gain.G0', xaxis='time', yaxis='phase', iteraxis='antenna', gridrows=3, gridcols=3, coloraxis='spw')
```
Similarly, to check if we can combine scans
```
plotms(vis='selfcal_gain.G0', xaxis='time', yaxis='phase', antenna=<ant>, iteraxis='spw',gridrows=3, gridcols=3, coloraxis='scan')
```