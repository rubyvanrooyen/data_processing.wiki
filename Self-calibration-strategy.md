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
Resulting dirty image gives SNR = 0.0008595574428378256 Jy, set the clean threshold to 3 times the RMS value approx 3 mJy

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
