# When did 911 calls peak in Montgomery County?

I analyzed **99,492 calls** from Montgomery County, Pennsylvania. Across 183 weekdays, the busiest hour was **5–6 p.m.** with 5,024 calls. The hour before it had 4,979.

![Weekday calls by hour. The two tallest bars are 4–5 p.m. with 4,979 calls and 5–6 p.m. with 5,024.](assets/weekday-calls.png)

The difference was just 45 calls, so I checked how often one hour was busier than the other. **Each led on 89 weekdays.** They tied on the other five.

[Notebook](Emergency%20-%20911%20Calls.ipynb) · [Data](911.csv) · [Run it locally](#run-it-locally)

## How did the mix of calls change?

Emergency medical services (EMS) accounted for the most calls overall. Traffic led from 5 to 6 p.m., making up **48% of calls** compared with 36.4% across the other weekday hours combined.

| Call type | 5–6 p.m. calls | 5–6 p.m. share | Share at other hours |
| --- | ---: | ---: | ---: |
| Traffic | 2,413 | 48.0% | 36.4% |
| EMS | 1,903 | 37.9% | 49.0% |
| Fire | 708 | 14.1% | 14.6% |

Of those 2,413 traffic calls, 1,787 reported vehicle accidents and 422 reported disabled vehicles. Multiple calls could refer to the same incident.

## Which records did I use?

I used the copy of the [Montgomery County 911 dataset](https://www.kaggle.com/datasets/mchirico/montcoalert) included in this repo. It covers **December 10, 2015 through August 24, 2016**.

- I counted each row once, including the 43 calls without a township.
- The file starts at 5:40 p.m. and ends at 11:17 a.m. I excluded those two partial dates from time comparisons, leaving **99,245 calls across 257 dates**. Of those calls, 73,773 fell on weekdays.
- I found five gaps of at least two hours between records. Even after excluding the dates those gaps touched, 5–6 p.m. still led.

The notebook also compares days of the week, tracks calls by calendar month and shows which townships and ZIP codes had the most calls.

## Run it locally

I used Python 3.12. The CSV is included.

```bash
git clone https://github.com/dhrxv8/Emergency-911-Calls.git
cd Emergency-911-Calls
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook "Emergency - 911 Calls.ipynb"
```

On Windows, use `py -3.12 -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell.

In Jupyter, select **Run → Run All Cells**. The notebook recreates the chart above in `assets/weekday-calls.png`.
