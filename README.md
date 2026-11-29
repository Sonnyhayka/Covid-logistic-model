# Covid-logistic-model

A small Python script that models early Covid-19 spread in five countries (Austria, Italy, Netherlands, Switzerland, Turkey) with a logistic growth model. Each country has its own growth rate `r` and case limit `N`, and every run starts from 10 cases.

The script steps the model forward one day at a time for 31 days, then shows two plots: one line per country, and a 3D view with the countries side by side.

## Run it

```bash
pip install numpy pandas matplotlib
python main.py
```

Close the first plot window to see the 3D one.

## Change it

The numbers live at the top of `main.py`:

- `countries` holds `r` and `N` for each country
- `days` is how many days to simulate
- `initial_infected` is the starting case count

Each day uses `next = prev + r * prev * (1 - prev / N)`.
