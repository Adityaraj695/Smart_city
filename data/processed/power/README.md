# Power Infrastructure Analysis – Patiala

## Objective
Identify geographic areas that may require further investigation
of electricity infrastructure coverage and feeder reliability.

## Data sources
- OpenStreetMap power infrastructure data
- Population raster: Patiala 2024, 100m
- PSPCL feeder reliability reports

## Analysis performed
1. Extracted and classified mapped power infrastructure.
2. Created a 500m analysis grid.
3. Aggregated population raster values into grid cells.
4. Calculated infrastructure indicators.
5. Developed a relative geographic priority score.
6. Processed feeder reliability records from seven divisions.
7. Calculated division-level reliability risk indicators.
8. Performed data-quality and model consistency checks.

## Model interpretation
The geographic priority score is an exploratory screening measure.
It does not directly measure electricity demand, supply shortages,
or actual power consumption.

Feeder interruption indicators describe reported reliability,
not electricity consumption.

## Data limitations
- OpenStreetMap may not contain every electricity asset.
- Population raster units and interpretation must be documented.
- Model Town consumer and load fields contain flagged zero values.
- PSPCL reporting periods must be confirmed as comparable.
- Geographic boundaries and division coverage should be checked
  before making district-wide operational claims.

## Validation
- Scoring formula consistency: passed.
- Score range: passed.
- Priority category consistency: passed.
- Raster pixel assignment: no unassigned or duplicate pixel centres.