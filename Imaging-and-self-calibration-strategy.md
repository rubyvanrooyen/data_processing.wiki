Self calibrate on the maser or continuum source after standard calibration in an attempt to improve SNR.

Image the continuum data of the spectral line observation to evaluate the dynamic range to detect weak lines.

Create a dirty image to get an idea of clean threshold to use
```
msfile='1627186165_sdp_l0-3c39-cont.ms'
imsize=10000
cellsize='0.8arcsec'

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