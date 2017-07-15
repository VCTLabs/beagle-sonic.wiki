TODO list for capture software
==============================

For TX and prudaq_capture:

* switch from 20 kHz to 40 kHz
* add defined TX burst sequence

  - do N short burts on alternate axes
  - average over N for each axis
  - make N a parameter and optimize

For RX and tof_analysis:

* process average of N bursts for one ToF measurement
* process each ToF measurement per axis

  - produce U and V wind vectors
  - goal is 360 samples minimum for avarage wind vectors
    (at least 360 wind "samples" for 1-minute average)
  - produce 1, 5, 15, 60 minute wind averages

Sensors and Hardware
====================

* use lab equipment and Murata sensors until Maxq hardware is available
* RX output is small for Maxq, probably also Murata
* will need to make simple filter/preamp (RX signal -> BPF -> preamp -> LPF)
* use scope on RX side to measure signal properties

