## Syntax:

SONDE file format is comma separated variables (CSV) 
https://tools.ietf.org/html/rfc4180.html

6 columns of data

## Variables contained in the file:
Data heading are

* hdr_hdrtime 
* trigger_type
* hold_delay
* triggering_asic
* triggering_channel
* sample

## Code needed to read the format

Any CSV reader, e.g. python csv.reader, Excel etc
