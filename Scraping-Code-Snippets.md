## See length of JSON file

You can use the command line tool [jq](https://stedolan.github.io/jq/) to check the length of our json file. [Install](https://stedolan.github.io/jq/download/) then run:

```sh
jq length output.json
```


## Parse Date

You can parse a date string and change it into a different format with the Python datetime module, and the [strftime(), strptime() format codes](https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior).

Eg, from `November 20, 2020` to `2020-11-20`.

```python
from datetime import datetime

IN_DATE_FMT = "%B %d, %Y"
OUT_DATE_FMT = "%Y-%m-%d"

date_string = "November 20, 2020"
dt = datetime.strptime(date_string, IN_DATE_FMT)
publication_date = dt.strftime(OUT_DATE_FMT)

# publication_date == 2020-11-20
```