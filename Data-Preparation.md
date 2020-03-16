# BrainVoyager Data Format (VTC)

## Loading Data 

## Saving Data

> VMP = BVQXfile('new:vmp');
> VMP.NrOfMaps = 6;
> VMP.XStart = VTC.XStart;
> VMP.XEnd = VTC.XEnd;
> VMP.YStart = VTC.YStart;
> VMP.YEnd = VTC.YEnd;
> VMP.ZStart = VTC.ZStart;
> VMP.ZEnd = VTC.ZEnd;
> VMP.Resolution = VTC.Resolution;
> VMP.Map(1).Type = 2;
> VMP.Map(1).LowerThreshold = 0.2;
> VMP.Map(1).UpperThreshold = 0.6;
> VMP.Map(1).Name = 'R';
> VMP.Map(1).RGBLowerThreshPos = [0 0 100];
> VMP.Map(1).RGBUpperThreshPos = [0 0 255];
