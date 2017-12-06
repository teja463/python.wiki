## Datetime
* You need to import the date time from the date time library.
```python
from datetime import datetime
```
* Now to get the current date and time call now() method on the datetime.
```python
now = datetime.now
print now
```
## Extracting Information

```python
current_year = now.year
current_month = now.month
current_day = now.day

print now.year
print current_month
print current_day
```
## Date Formating
```python
from datetime import datetime
now = datetime.now()
print '%s/%s/%s' % (now.month, now.day, now.year) # To print in mm/dd/yyyy format
print '%s:%s:%s' % (now.hour, now.minute, now.second) # To print time in hh:mm:ss format
```