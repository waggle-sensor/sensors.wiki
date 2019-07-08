# SPEC Chemical Sensor Overview

The chemical sensor board used by the nodes measures the airborne concentration (PPM) of the following gasses:

* Total Reducing Gases
* Total Oxidizing Gases
* SO2
* H2S
* O3
* NO2
* CO

The sensor board consists of multiple chemical pallets which generate an electrical current in response to each of these gasses. Once we measure these electrical currents, we indirectly derive the concentration. We now go into the details of how this this process works.

As a starting point, SPEC has already calibrated each board individually and has provided us the following data:

* Zero current factor for each gas.
* Temperature sensitivity of the zero current for each gas.
* Current sensitivity for each gas.
* Cross sensitivity matrix covering all the gasses.

Given this data, we now continue with the rest of the process:

Step 1: Sample current sensors for all chemical pallets and four onboard temperature sensors.

Step 2: Compute the average of the four onboard temperature samples to get the *board temperature*.

Step 3: Compute the *zero current* for each gas:

```
ZeroCurrent = ZeroCurrentFactor * exp((BoardTemperature - 40C) / TemperatureSensitivity) [For Each Gas]
```

Step 4: Compute the uncorrected PPM from the current for each gas.

```
UncorrectedPPM = (MeasuredCurrent - ZeroCurrent) / CurrentSensitivity [For Each Gas]
```

Step 5: Compute the PPMs from uncorrected PPMs by applying the cross sensitivity matrix. This is to account for possible cross sensitivities in the electrochemical sensors.

```
PPMs = M * UncorrectedPPMs [Combined Gasses]
```

Step 6: Apply "advanced filter" to O3 and NO2 PPM to get filtered O3' and NO2' values. The filter is given by the expression:

```
O3 < 0 and NO2 < 0 =>
    O3' = 0
    NO2' = 0

O3 > 0 and NO2 < 0 =>
    O3' = O3 + NO2
    NO2' = 0

O3 < 0 and NO2 > 0 =>
    O3' = 0
    NO2' = O3 + NO2


O3 > 0 and NO2 > 0 =>
    O3' = O3
    NO2' = NO2
```

The advanced filter was provide by SPEC as a way to account for the fact that certain chemical pallets react and then mask gasses from reacting with other pallets.

## Reference Code

The current conversion code can be found on Github [here](https://github.com/waggle-sensor/pywaggle/blob/master/waggle/protocol/v5/utils/chemsense.py).
