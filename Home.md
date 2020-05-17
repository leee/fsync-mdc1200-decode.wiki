# Capturing live data from an RTL-SDR
Update the frequency (Hz), tuning error (PPM), and gain (dB)

```
rtl_fm -f 446125000 -s 24000 -p -15 -g 0 | sox -traw -r24000 -e signed-integer -L -b16 -c1 -V1 -v2 - -traw -e unsigned-integer -b8 -c1 -r8000 - highpass 200 lowpass 4000 | ./demod -
```

# MDC Opcodes
See the `op` field in the JSON output.

## ID (01)
`unitID` is the caller
```
{"type":"MDC1200","timestamp":"1589673088","op":"01","arg":"80","unitID":"0900","ex0":"00","ex1":"00","ex2":"00","ex3":"00","timestamp_relative":"2048"}
```

## Emergency (00)
`unitID` is the user with emergency traffic

```
{"type":"MDC1200","timestamp":"1589673106","op":"00","arg":"80","unitID":"0900","ex0":"00","ex1":"00","ex2":"00","ex3":"00","timestamp_relative":"19584"}
```

## Call Alert (35)
`unitID` is the target, sender is split between `ex2` and `ex3` (0900)

```
{"type":"MDC1200","timestamp":"1589673162","op":"35","arg":"89","unitID":"0100","ex0":"83","ex1":"0d","ex2":"09","ex3":"00","timestamp_relative":"76096"}
```

## Radio Check (63)
`unitID` is the target, sender is split between `ex2` and `ex3` (0900)

```
{"type":"MDC1200","timestamp":"1589673189","op":"63","arg":"85","unitID":"0100","ex0":"83","ex1":"0d","ex2":"09","ex3":"00","timestamp_relative":"102336"}
```

## Remote Monitor (71)
`unitID` is the target, sender is split between `ex2` and `ex3` (0900)

```
{"type":"MDC1200","timestamp":"1589673273","op":"71","arg":"81","unitID":"0100","ex0":"83","ex1":"0d","ex2":"09","ex3":"00","timestamp_relative":"186112"}
```
