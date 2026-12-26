# Global Power Plant Insights

I built this Power BI dashboard to look at where the world's electricity comes from: which fuels, which countries and which plants. It has three pages and covers 2013 to 2019.

## Overview

![Overview page](images/overview.png)

The big picture. Coal is the largest source in this data (about 31%), followed by hydro (27%) and gas (21%).

## Oil & Gas

![Oil and Gas page](images/oil-gas.png)

A closer look at gas, oil and petcoke. Together they make up about 22% of the generation. The USA is far ahead of every other country here.

## Plants

![Plants page](images/plants.png)

Where the plants are and how big they are. Three Gorges Dam is the largest one, at 22,500 MW.

## Something I had to fix

My first version showed totals that were too high. The data has both reported and estimated generation, and I was adding the two together. I was also counting a plant's capacity once for every year.

Now each plant has one value per year (the reported one, or the estimate if nothing was reported), and capacity is counted once. It taught me to check a total against the raw data before trusting it.

## What I used

- **Power Query** to clean the data and turn the year columns into rows
- **DAX** for the measures ([see the full list](docs/DAX.md))
- **Power BI Desktop** for the visuals, with a [custom theme](theme/oil-gas-theme.json)

## Try it yourself

1. Download the `.pbix` file from the [dashboard](dashboard/) folder and open it in Power BI Desktop.
2. Use the slicers to pick a year, country or fuel.
3. To refresh the data, download the CSV and point the file path to it under **Transform data > Data source settings**.

## Data

[Global Power Plant Database](https://www.kaggle.com/datasets/wri/global-power-plant-database) by the World Resources Institute.

## Keep in mind

- Some years have data for many more plants than others, so don't read the 2017 jump as real growth.
- Estimates are model values, not measurements.
- This is power plant data. It says nothing about oil field production.

## Folder structure

```
├── dashboard/   Power BI file (.pbix)
├── images/      screenshots of the three pages
├── docs/        DAX measures
├── theme/       colour theme
└── README.md
```
