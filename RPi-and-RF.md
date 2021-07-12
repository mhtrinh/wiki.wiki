# Record RF signal
* Use the modified `rpi_rf.py` from [here](https://github.com/mhtrinh/iot-rpi/blob/main/rfToMqtt/rpi_rf.py). [diff from original](https://github.com/mhtrinh/iot-rpi/commit/37820c2bc39ce0bdf9e27c7a5ac64d715a445e94#diff-3b93b4380586a0428f3fdd7f62bb42fcfdd2486a4322bd84b62eef6f1454a7e1)
* Sniffing code example:
```python3
#!/usr/bin/env python3

import argparse
import signal
import sys
import time
import logging

from rpi_rf import RFDevice

recDurationSec=15
rfdevice = None

# pylint: disable=unused-argument
def exithandler(signal, frame):
    rfdevice.cleanup()
    sys.exit(0)

logging.basicConfig(level=logging.INFO, datefmt='%Y-%m-%d %H:%M:%S',
                    format='%(asctime)-15s - [%(levelname)s] %(module)s: %(message)s', )

parser = argparse.ArgumentParser(description='Receives a decimal code via a 433/315MHz GPIO device')
parser.add_argument("output",type=str,help="Record ouput path")
parser.add_argument('-g', dest='gpio', type=int, default=26,
                    help="GPIO pin (Default: %(default)s)")

args = parser.parse_args()

signal.signal(signal.SIGINT, exithandler)
rfdevice = RFDevice(args.gpio)
rfdevice.enable_rx()
rfdevice.recordToFile(args.output)
timestamp = None
logging.info("Listening for codes on GPIO " + str(args.gpio))
start=time.time()
while True:
    if rfdevice.rx_code_timestamp != timestamp:
        timestamp = rfdevice.rx_code_timestamp
        logging.info(str(rfdevice.rx_code) +
                     " [pulselength " + str(rfdevice.rx_pulselength) +
                     f", bitlength {rfdevice.rx_bitlength}" +
                     ", protocol " + str(rfdevice.rx_proto) + "]")
    time.sleep(0.01)
    if time.time() - start > recDurationSec:
        break
rfdevice.cleanup()
```
* This will record the last N transition duration before a long silent period, which usually happen and the end of a button click:
```926,361,918,367,303,966,919,360,316,966,306,1000,920,362,309,966,917,380,897,365,919,366,912,361,921,368,301,982,303,9122,930,362,303,967,309,956,928,364,315,955,355,924,920,353,1174,317,158,958,310,954,929,362,919,355,320,976,905,368,304,972,311,998,921,359,312,966,918,358,929,350,1003,282,920,357,921,370,301,987,299,9124,931,354,317,958,313,962,926,354,316,1016,263,958,927,373,906,401,309,964,308,965,921,359,918,366,305,969,916,388,279,977,309,992,920,365,304,976,910,358,925,357,923,360,916,374,908,364,307,50041```

# Plot RF signal
* See : https://github.com/mhtrinh/wiki/blob/master/images/plotRF.ipynb

# RF protocol
* See: https://github.com/sui77/rc-switch/wiki/KnowHow_LineCoding

# KS door bell protocol
* Manual: https://fccid.io/2ANPS-KSSF20R/User-Manual/User-Manual-3994199.pdf
* Very similar to protocol 1
* 2500 usec sync
* 500 pulse length
* 33 bit signal
* 0 and 1 bit as protocol 1 : 0 == (1 high + 3 low)  and 1 == (3 high + 1 low)
* When receiving: can get detected as protocol 4 with pulselength 430
* Decimal to binary: `print("{0:034b}".format(4939414798))`
* Binary to decimal: https://www.rapidtables.com/convert/number/binary-to-decimal.html
## KS code
```
4920409578 : 01001001 010100011 101111101 11101010
4939414798 : 01001001 100110100 101111101 00001110
5509840176 : 01010010 000110100 101111101 00110000
```