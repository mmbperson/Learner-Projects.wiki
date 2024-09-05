# Exploration: Completed by Future Date

```
from datetime import datetime
from datetime import timedelta
from datetime import date

today = date.today()
print("Today is:", today)

progress = input("Which day are you on?\n")
difference = 100-int(progress)
goal = today + timedelta(days=difference)
print("Your estimated to completion date:\n\n", goal)
```

## The Idea
I was curious to know when I'd be done with my 100 days of Python class by.

## Research
- [Python: calendar — General calendar-related functions](https://docs.python.org/3/library/calendar.html)
- [GeeksForGeeks: Python | Calendar Module](https://www.geeksforgeeks.org/python-calendar-module/)
- [RealPython: The Python calendar Module: Create Calendars With Python](https://realpython.com/python-calendar-module/)
- [Programiz: How to get current date and time in Python?](https://www.programiz.com/python-programming/datetime/current-datetime)
- [CodeCademy: Variable subtraction](https://www.codecademy.com/forum_questions/5034eb4007dfcf00020001fb)
- [GeeksForGeeks: How to add Days to a Date in Python?](https://www.geeksforgeeks.org/how-to-add-days-to-a-date-in-python/)

## Process
- First I needed to find out how to get today's date.
- Printed to test.
- Next, I had to figure out how I would calculate the days into the future.
- Then, I needed to figure out how to add days to today's day. A simple today+1 wouldn't work.
- I imported datetime timedelta from datetime, then print tested being able to add a day to today's date
- I ran into an issue calculating for the difference, because progress was still a string, so i made that into an integer
- I got a successful final print

### Lessons Along The Way


