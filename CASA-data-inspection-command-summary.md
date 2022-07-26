Inspection of calibrator observation data for flagging    
```
msfile = <filename>.ms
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