# NYC buildings with an open UNSAFE facade report

A monthly CSV of New York City buildings whose newest Local Law 11 facade inspection report says UNSAFE. One row per building.

- **Newest file:** [`nyc-unsafe-facades-latest.csv`](nyc-unsafe-facades-latest.csv)
- **Past files:** [`data/`](data/), one per month, named by the date the data was pulled
- **Updated:** on the 1st of each month
- **License:** [CC BY 4.0](LICENSE). Credit "FirstLook Facade" with a link to https://firstlookfacade.com/data
- **Also at:** https://firstlookfacade.com/data

As of December 5, 2026: 149 buildings (Manhattan 81, Queens 30, Brooklyn 22, Bronx 16), and 24 of them have no active sidewalk shed permit.

## What counts

Every NYC building taller than six stories gets its facade inspected every five years under Local Law 11 (the Facade Inspection and Safety Program, FISP). The inspector files SAFE, SWARMP (safe, with repairs needed) or UNSAFE with the Department of Buildings.

A building is in this file when its newest filing says UNSAFE and was filed in the last 90 days.

## How it's built

1. Pull every filing from DOB's facade dataset on NYC Open Data, [xubg-57si](https://data.cityofnewyork.us/d/xubg-57si).
2. Drop DOB's test records (street names like BOGUS or TEST).
3. Keep each building's newest filing (by BIN). The dataset's `current_status` column lags: when an owner finishes repairs, the engineer files an amended report, but `current_status` can say UNSAFE for weeks after. In November 2026 it still listed 59 buildings as UNSAFE after their owners had filed a sign-off. Using the newest filing avoids that.
4. Match each building to active sidewalk shed permits in DOB NOW, [rbx6-tga4](https://data.cityofnewyork.us/d/rbx6-tga4).

`sidewalk_shed_permit = no` means DOB has no active shed permit on file. It doesn't prove the sidewalk is unprotected: the unsafe spot can be on a rear wall or courtyard, or the paperwork can be behind.

## Columns

| Column | What it holds |
|---|---|
| `borough` | Manhattan, Bronx, Brooklyn, Queens or Staten Island |
| `address` | House number and street, as filed with DOB |
| `bin` | DOB Building Identification Number |
| `bbl` | Borough, block and lot (10 digits), for joining to PLUTO and HPD data |
| `block`, `lot` | Tax block and lot |
| `floors` | Number of stories |
| `status` | UNSAFE for every row |
| `filing_date` | Date of the building's newest facade report (YYYY-MM-DD) |
| `filing_type` | Initial, Subsequent or Amended |
| `cycle` | FISP inspection cycle (10 is the current one) |
| `sidewalk_shed_permit` | `yes` if DOB NOW shows an active sidewalk shed permit, otherwise `no` |
| `dob_building_profile` | Link to the building's page on DOB's BIS site |

Rows are sorted by borough, newest filing first.

## Caveats

The source is public City data, and it can be late or wrong. Check a building on DOB's site before you act on a single row. This file is not affiliated with the NYC Department of Buildings.

## Contact

hello@firstlookfacade.com
