[python file](../blob/master/code/cgi-bin/temperature.py)  
[html template](../blob/master/code/cgi-bin/temperature.html)
### Notes
`/cgi-bin/temperature.py`  
Temperature.py reads temperature.html and replaces `<!-- tag -->` with the current temperature which it fetches.  
For temperature.py to work, `tempSensor.py` must be located in `/var/www/scripts`.  
