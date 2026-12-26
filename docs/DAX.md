# DAX Measures

Table: `global_power_plant_database`

## Used in the dashboard

### Total Generation
Total electricity generated (GWh).

```DAX
Total Generation =
SUM(global_power_plant_database[Generation_GWh])
```

### Total Capacity MW
Installed capacity, counting each plant once.

```DAX
Total Capacity MW =
SUMX(SUMMARIZE(global_power_plant_database, global_power_plant_database[gppd_idnr], global_power_plant_database[capacity_mw]),
global_power_plant_database[capacity_mw])
```

### Plant Count
Number of unique plants.

```DAX
Plant Count =
DISTINCTCOUNT(global_power_plant_database[gppd_idnr])
```

### Fuel Types
Number of fuel types.

```DAX
Fuel Types =
DISTINCTCOUNT(global_power_plant_database[Primary Fuel])
```

### Countries
Number of countries.

```DAX
Countries =
DISTINCTCOUNT(global_power_plant_database[country_long])
```

### Avg Plant MW
Average capacity per plant.

```DAX
Avg Plant MW =
DIVIDE([Total Capacity MW], [Plant Count])
```

### Oil Gas Share %
Share of total generation from the fuels on the page (Gas, Oil, Petcoke).

```DAX
Oil Gas Share % =
DIVIDE([Total Generation], CALCULATE([Total Generation], REMOVEFILTERS(global_power_plant_database[Primary Fuel])))
```

### Avg Load Factor
Average of actual output divided by maximum possible output, per plant and year.

```DAX
Avg Load Factor =
AVERAGEX(global_power_plant_database, DIVIDE(global_power_plant_database[Generation_GWh] * 1000,
global_power_plant_database[capacity_mw] * 8760))
```

## Other measures in the model (not shown on any page)

### Previous Year Generation
Generation of the year before the selected year.

```DAX
Previous Year Generation =
VAR CurrentYear = SELECTEDVALUE(global_power_plant_database[Year])
RETURN
CALCULATE(
    [Total Generation],
    global_power_plant_database[Year]= CurrentYear - 1
)
```

### YoY Growth %
Change from the previous year. Coverage differs by year.

```DAX
YoY Growth % =
VAR y = MAX(global_power_plant_database[Year])
VAR cur = CALCULATE([Total Generation], global_power_plant_database[Year] = y)
VAR prev = CALCULATE([Total Generation], global_power_plant_database[Year] = y - 1)
RETURN DIVIDE(cur - prev, prev)
```

### Max Potential Generation
Output at full capacity all year.

```DAX
Max Potential Generation =
SUM('global_power_plant_database'[capacity_mw]) * 8760 / 1000
```

### Energy Gap
Maximum possible minus actual generation.

```DAX
Energy Gap =
[Max Potential Generation] - [Total Generation]
```

### Downtime %
Unused share of maximum possible generation. This is not measured downtime.

```DAX
Downtime % =
DIVIDE([Energy Gap], [Max Potential Generation], 0)
```
