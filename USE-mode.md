> **Review note:** This page is a practical summary of USE mode based on the 2025 manuals and the current IdrAgra inputs. It should be reviewed by a model maintainer.

Select USE mode with [`Mode = 1`](IdrAgra-parameters-guide#mode) when irrigation must be limited by the water available from specified sources. Unlike [NEED modes](NEED-modes), USE mode can leave some crop demand unsatisfied when the available delivery is insufficient.

## Main concepts

**Irrigation unit (IU), or irrigation district**  
An area supplied through the same delivery system. `irr_units.asc` assigns each irrigated cell to an irrigation unit.

**Water source**  
A monitored or estimated supply that can deliver water to one or more irrigation units. Examples include monitored diversions, internal reuse, collective runtime sources, and private wells.

**Conveyance efficiency**  
The fraction of water that reaches an irrigation unit after conveyance and distribution losses. `conv_eff.asc` supplies this value for each cell.

**Irrigation method**  
The field application method assigned through `irr_meth.asc`. It controls application depth, activation thresholds, timing, wetted fraction, interception, and losses; see [Irrigation modes and inputs](Irrigation-modes-and-inputs#irrigation-methods).

## How water reaches cells

For each day of the irrigation season, IdrAgra:

1. reads or estimates the water available from each source;
2. directs the specified share of each source to its connected irrigation units;
3. applies conveyance efficiency;
4. identifies cells whose crops and soil-water conditions allow irrigation; and
5. distributes the available water among those cells.

Water that cannot yet provide a usable application may be carried into the following day. Any remaining water after the unit has been processed is reported as surplus. Private-well irrigation is considered separately for districts that allow it.

## Water-source types

The `SOURCE_TYPE` column in `watsources.txt` accepts:

| Code | Source represented |
|---:|---|
| 1 | first monitored-source series |
| 2 | second monitored-source series |
| 3 | monitored internal-reuse series |
| 4 | collective source estimated from runtime and activation settings |

Each row connects a source to an irrigation district and gives the fraction of that source directed to the district. A source may therefore appear in more than one row.

## Required inputs

Set the following in `idragra_parameters.txt`:

- [`Mode = 1`](IdrAgra-parameters-guide#mode);
- [`IrrMethPath`](IdrAgra-parameters-guide#irrmethpath) and [`IrrMethFileName`](IdrAgra-parameters-guide#irrmethfilename);
- [`WatSourPath`](IdrAgra-parameters-guide#watsourpath);
- [`WatSources_fn`](IdrAgra-parameters-guide#watsources_fn) for source-to-district connections; and
- [`IrrDistr_list_fn`](IdrAgra-parameters-guide#irrdistr_list_fn) for district settings.

The spatial folder set by [`InputPath`](IdrAgra-parameters-guide#inputpath) must contain `irr_meth.asc`, `irr_units.asc`, and `conv_eff.asc`, or the required yearly irrigation-method maps when land use varies. Source-series files are required for the source types declared in `watsources.txt`.

Use [`StartIrrSeason`](IdrAgra-parameters-guide#startirrseason) and [`EndIrrSeason`](IdrAgra-parameters-guide#endirrseason) as the general irrigation season. Individual irrigation methods may override those dates.

## Relevant outputs

USE mode can write daily tables for irrigation-unit supply, used water, surplus, carried-over water, private supply, and delivery order. Their current filenames and meanings are listed under [USE-mode and station tables](Simulation-outputs#use-mode-and-station-tables).

For a complete file inventory, see **Project structure** and [Simulation outputs](Simulation-outputs).
