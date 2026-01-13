# British Airways Lounge Eligibility — Excel Lookup Model

This workbook builds a simple, reusable model to estimate how many passengers are likely to be eligible for different lounge tiers, based on a future flight schedule. The goal is to create a **category-based lookup table** (not flight-by-flight rules) so the same model can be applied to future or unknown schedules.

---

## What this project does

1. **Creates a flight category for each schedule row**
   - Uses stable schedule features (e.g., haul type, arrival region, time-of-day).
   - Avoids using flight numbers and aircraft types so the model scales to future schedules.

2. **Builds a lounge eligibility lookup table**
   - Each category is assigned an estimated eligibility percentage for:
     - Tier 1 (hypothetical top-tier demand)
     - Tier 2
     - Tier 3

3. **Applies lookup percentages back to the schedule**
   - Uses `XLOOKUP` to attach the correct tier percentages to each flight based on its category.
   - Multiplies total passengers by tier percentages to estimate eligible passenger counts.

---

## Key Excel concepts used

### 1) Excel Tables
I converted the schedule range into an Excel **Table** (Ctrl + T). Tables make formulas easier to read and automatically fill down as new rows are added.

Benefits:
- Structured references (e.g., `[@Category]`)
- Auto-expanding ranges
- More reliable formulas than hard-coded cell ranges

---

### 2) Structured references: `[@[Column]]` and `[@Column]`
Inside a Table row, `[@Column]` refers to the value in **the current row** of that column.

Examples:
- `[@FIRST_CLASS_SEATS]` → First class seats for this specific flight row
- `[@HAUL]` → “SHORT” or “LONG” for this row
- `[@Category]` → the category label assigned to this row

Note: Both `[@Column]` and `[@[Column]]` can work, and depends on the excel, in mine I used `[@[Column]]`

---

## Main formulas used

### A) Total passengers per flight (`Total_PAX`)
I created a `Total_PAX` column using the sum of seat counts:

```excel
=[@FIRST_CLASS_SEATS]+[@BUSINESS_CLASS_SEATS]+[@ECONOMY_SEATS]
```

(Optionally, a load factor can be applied, but this model keeps it simple.)

### B) Creating a reusable category using `IF`

I created a `Category` column using high-level rules:

If `HAUL = "SHORT"` → group by time of day

If `HAUL = "LONG"` → group by arrival region

```excel
=IF([@HAUL]="SHORT","SHORT_"&[@TIME_OF_DAY],"LONG_"&[@ARRIVAL_REGION])
```

### C) Creating the complete list of categories with `SORT(UNIQUE())`

To make sure the lookup table includes every possible category from the schedule, I used:

```excel
=SORT(UNIQUE(ScheduleTable[Category]))
```

Note: SORT(UNIQUE(...)) returns a spilled range, so it must be placed outside any Excel Table.

### D) Building the lookup table (named `lookup_table`)

I created a separate Excel Table named lookup_table with columns:

- `Category`

- `TIER1_PCT`

- `TIER2_PCT`

- `TIER3_PCT`

Each row corresponds to one Category and stores the assumed percentages.

### E) Applying assumptions using `XLOOKUP`

In the schedule sheet, I used `XLOOKUP` to fetch tier percentages from the `lookup_table` by category.

For tier 1 percentage:

```excel
=XLOOKUP([@Category], lookup_table[Category], lookup_table[TIER1_PCT])
```

### F) Estimating eligible passengers per flight

After pulling the tier % into the row, I estimated eligible lounge passengers:

Tier 1 eligible passengers:

```excel
=ROUND([@Total_PAX]*[@TIER1_PCT],0)
```

Why this approach works well for planning

- Category-based: Assumptions apply by group, not by specific flight details.

- Scalable: Any future schedule can be categorized using the same rules.

- Maintainable: Updating assumptions only requires changing the lookup table.

- Auditable: Category logic and tier percentages are visible and easy to explain.

