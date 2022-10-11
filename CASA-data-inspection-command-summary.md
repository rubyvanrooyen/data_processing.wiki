## Inspection of calibrator observation data for flagging    
```
msfile='1627186165_sdp_l0-cal.ms'
listobs(msfile)
```

Identify field names, integration time and number of channels (basic averaging parameters for `plotms`)
```
...
2022-07-26 11:14:19	INFO	listobs::MSMetaData::_computeScanAndSubScanProperties 	Computing scan and subscan properties...
2022-07-26 11:14:19	INFO	listobs::ms::summary	Data records: 439200       Total elapsed time = 13403.3 seconds
2022-07-26 11:14:19	INFO	listobs::ms::summary+	   Observed from   25-Jul-2021/04:12:32.1   to   25-Jul-2021/07:55:55.3 (UTC)
...
...
2022-07-26 11:14:19	INFO	listobs::ms::summary	Fields: 2
2022-07-26 11:14:19	INFO	listobs::ms::summary+	  ID   Code Name                RA               Decl           Epoch   SrcId      nRows
2022-07-26 11:14:19	INFO	listobs::ms::summary+	  0    T    J0408-6545          04:08:20.380000 -65.45.09.10000 J2000   0         188490
2022-07-26 11:14:19	INFO	listobs::ms::summary+	  1    T    J0108+0134          01:08:38.770000 +01.35.00.30000 J2000   1         250710
2022-07-26 11:14:19	INFO	listobs::ms::summary	Spectral Windows:  (1 unique spectral windows and 1 unique polarization setups)
2022-07-26 11:14:19	INFO	listobs::ms::summary+	  SpwID  Name   #Chans   Frame   Ch0(MHz)  ChanWid(kHz)  TotBW(kHz) CtrFreq(MHz)  Corrs
2022-07-26 11:14:19	INFO	listobs::ms::summary+	  0      none    4096   TOPO    1639.256        13.062     53500.0   1665.9992   XX  XY  YX  YY
...
```

```
0    J0408-6545 (scan=1,12,27)
1    J0108+0134 (scan=2,4,6,8,10,13,15,17,19,21,23,25,28,30)
```

Inspect flux and gain calibrators for phase/amplitude outliers (RFI channels in passband)
```
avgtime = '13405'

fieldname = 'J0408-6545'
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')

fieldname = 'J0108+0134'
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
```

Inspect calibrators for bad scans to remove, as well as focus on gain calibrator to get an idea of gain solution interval
```
avgchannel = '4096'

fieldname = 'J0408-6545'
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, coloraxis='corr', avgantenna=True)

fieldname = 'J0108+0134'
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgbaseline=True, coloraxis='corr', iteraxis='scan', gridrows=3, gridcols=3)
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='data', field=fieldname, avgchannel=avgchannel, averagedata=True, avgscan=True, coloraxis='corr', avgantenna=True)
```

Note: When inspecting data cleaned using the CARACal RFI masks, baseline averaging will lead to unexpected results due to NaN values not being handled correctly in the `plotms` averaging. In that case, remove `avgbaseline=True`.


## Check calibration table results and refine gaincal solution interval.

```
fieldname = 'J0408-6545'

ktable='3C39_comet-1627186165_sdp_l0-1gc_primary.K1'
plotms(vis=ktable, xaxis='ant1', yaxis='delay', field=fieldname, coloraxis='antenna1')

btable='3C39_comet-1627186165_sdp_l0-1gc_primary.B1'
plotms(vis=btable, xaxis='freq', yaxis='phase', field=fieldname, coloraxis='baseline')
plotms(vis=btable, xaxis='freq', yaxis='phase', field=fieldname, coloraxis='baseline', plotrange=[1.656, 1.674, -0.5, 0.8])
plotms(vis=btable, xaxis='freq', yaxis='amp', field=fieldname, coloraxis='baseline')

gtable='3C39_comet-1627186165_sdp_l0-1gc_primary.G1'
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, gridrows=3, gridcols=3, coloraxis='corr')
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, gridrows=3, gridcols=3, coloraxis='spw')
plotms(vis=gtable, xaxis='time', yaxis='phase', antenna=<ant>, iteraxis='spw', gridrows=3, gridcols=3, coloraxis='scan')
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, gridrows=3, gridcols=3, coloraxis='scan')
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, coloraxis='scan')
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='scan', field=fieldname, coloraxis='baseline')

plotms(vis=gtable, xaxis='time', yaxis='phase', field=fieldname, scan='1', iteraxis='antenna', coloraxis='corr')
plotms(vis=gtable, xaxis='time', yaxis='phase', field=fieldname, scan='12', iteraxis='antenna', coloraxis='corr')

plotms(vis=gtable, xaxis='time', yaxis='phase', field=fieldname, coloraxis='baseline')
plotms(vis=gtable, xaxis='time', yaxis='amp', field=fieldname, coloraxis='baseline')


fieldname = 'J0108+0134'

ktable='3C39_comet-1627186165_sdp_l0-1gc_secondary.K1'
plotms(vis=ktable, xaxis='ant1', yaxis='delay', field=fieldname, coloraxis='antenna1')

gtable='3C39_comet-1627186165_sdp_l0-1gc_secondary.G0'
gtable='3C39_comet-1627186165_sdp_l0-1gc_primary_append-0.G1'
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, gridrows=3, gridcols=3, coloraxis='corr')
plotms(vis=gtable, xaxis='time', yaxis='phase', iteraxis='antenna', field=fieldname, coloraxis='scan')


```


Check calibration results on calibrators
```

```





```
msfile = '1627186165_sdp_l0-cal.ms'
avgtime = '13405'
avgchannel = '4096'


calibrator = 'J0408-6545'
calibrator = 'J0108+0134'


plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='corr', iteraxis='antenna', gridrows=3, gridcols=3)
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=fieldname, avgtime=avgtime, averagedata=True, avgscan=True, coloraxis='baseline', iteraxis='antenna')



plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=fieldname, avgtime=avgtime, averagedata=True, coloraxis='scan', iteraxis='antenna', gridrows=3, gridcols=3)
plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=fieldname, avgtime=avgtime, averagedata=True, coloraxis='baseline', iteraxis='scan', scan='1,12', gridrows=2, gridcols=1)
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=fieldname, avgchannel=avgchannel, averagedata=True, coloraxis='baseline', iteraxis='scan', scan='1,12', gridrows=1, gridcols=2)



plotms(vis=msfile, xaxis='freq', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgtime=avgtime, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', ydatacolumn='corrected', field=calibrator, avgchannel=avgchannel, averagedata=True, avgscan=True, avgbaseline=True, coloraxis='corr', antenna='m005&m001')
```

Inspecting calibrated target
```
msfile='1627186165_sdp_l0-3c39-corr.ms'
avgtime = '13734'
avgchannel = '32768'

plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', avgtime=avgtime, averagedata=True, avgbaseline=True, avgchannel='1', coloraxis='corr', iteraxis='scan', plotrange=[1.661, 1.673, 0, 0])

plotms(vis=msfile, xaxis='time', yaxis='amp', correlation='XX,YY', averagedata=True, avgbaseline=True, avgchannel=avgchannel, coloraxis='corr')

plotms(vis=msfile, xaxis='uvdist', yaxis='amp', correlation='XX,YY', antenna='*&*', coloraxis='corr, avgchannel='32768', avgtime='13734')

plotms(vis=msfile, xaxis='time', yaxis='phase', correlation='XX,YY', averagedata=True, avgbaseline=True, avgchannel=avgchannel, coloraxis='corr')

```

Inspect line data ranges (after uvcontsub)
```
plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', avgtime=avgtime, averagedata=True, avgbaseline=True, avgchannel='1', coloraxis='corr', iteraxis='scan', spw='*:1.66494GHz~1.66681GHz')

plotms(vis=msfile, xaxis='freq', yaxis='amp', correlation='XX,YY', avgtime=avgtime, averagedata=True, avgbaseline=True, avgchannel='1', coloraxis='corr', iteraxis='scan', spw='*:1.66662GHz~1.66915GHz')
```