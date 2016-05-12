Welcome to the SDR-Detector wiki!

This project delivers a framework to implement scans and detections with a SDR (Software Defined Radio). Other components (like GNU Radio, Wireshark and GR-GSM) can be used by SDR-Detector.  

Implemented detections: https://github.com/He3556/SDR-Detector/wiki/Thread-level-and-score-calculation


(based on: Nodejs, npm and the Meteor platform. https://www.meteor.com/)


***


**Tools and Libraries**

Calculation of signal strength (power) with kalibrate-rtl (p1-kal)
https://github.com/steve-m/kalibrate-rtl/blob/master/src/c0_detect.cc#L111

PPM correction
https://github.com/steve-m/kalibrate-rtl/blob/master/src/kal.cc


**Country Codes Table:**

source: [github.com/musalbas/mcc-mnc-table](https://github.com/musalbas/mcc-mnc-table)
real source: [mcc-mnc.com](http://mcc-mnc.com/)