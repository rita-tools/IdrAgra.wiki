# `idragra_parameters.txt` guide

`idragra_parameters.txt` is the main configuration file controlling IdrAgra's behaviour.

It contains settings for the simulation mode and period, capillary rise, warm-up and initial conditions, input/output paths, meteorological interpolation, irrigation, and output generation.

Most settings are technically optional because IdrAgra applies internal defaults. Parameters without a safe code default are marked **Required**.

> [!NOTE]
> **How to use this reference:** parameter names, types, and defaults are intended to track the current IdrAgra parser. Explanatory text provides user guidance; where a setting is mode-specific, follow the linked mode page as well.

When IdrAgra is launched, it looks for `idragra_parameters.txt` in the working directory. A different file can be selected with the [`-f` / `-filename` command-line option](Command-line-arguments).

## On this page

- [File structure and syntax](#file-structure-and-syntax)
- [Input and output paths](#input-and-output-paths)
- [Simulation mode, period and conditions](#simulation-mode-period-and-conditions)
- [Meteorology, land use and sowing](#meteorology-land-use-and-sowing)
- [Periodic output](#periodic-output)
- [Soil-water, runoff and layer parameters](#soil-water-runoff-and-layer-parameters)
- [Irrigation season and source files](#irrigation-season-and-source-files)
- [Output controls](#output-controls)
- [DTx settings (deprecated)](#dtx-settings-deprecated)

## File structure and syntax

- Blank lines are ignored.
- Anything after `#` is a comment and is ignored.
- Most variables can appear in any order, but dependency-sensitive settings must precede the values that use them. In particular, place `SoilUsesNum` before `SimulatedSoilUses` and `DTxNumXs` before any `DTx_x` values.
- Group output switches such as `prt_all` act where they occur, so a later group switch can replace earlier individual choices.
- The accepted structure is `VariableName = value`.
- Variable names and values are not case-sensitive.
- Spaces and tabs are accepted around `=`.
- Multiple variables cannot be set on the same line.
- Folder paths are relative to the directory from which IdrAgra is run and must use `\\` as the delimiter.
- Paths containing spaces should be enclosed in quotes, for example `Path = "a path"`.
- Boolean variables accept only `T` (true) and `F` (false).

> [!IMPORTANT]
> **Order matters for a few settings.** Put `SoilUsesNum` before `SimulatedSoilUses`, and `DTxNumXs` before `DTx_x`. Output group switches such as `prt_all` are also applied where they occur, so a later group switch can override choices made earlier in the file.

---

## Input and output paths

### `OutputPath`
> **Type:** String · **Default:** `.\\sim_results\\`

Folder in which simulation results are written.

### `InputPath`
> **Type:** String · **Default:** `.\\spatial_data\\`

Folder containing spatialized model inputs.

### `MeteoPath`
> **Type:** String · **Default:** `.\\meteo_data\\`

Folder containing meteorological station data.

### `MeteoFileName`
> **Type:** String · **Default:** `weather_stations.dat`

Root-level file listing the meteorological input files.

### `PhenoPath`
> **Type:** String · **Default:** `.\\crop_series\\`

Folder containing crop phenology parameter files.

### `PhenoFileRoot`
> **Type:** String · **Default:** `pheno_`

Common prefix used by phenology files associated with meteorological stations.

### `IrrMethPath`
> **Type:** String · **Default:** `.\\irrmeth_data\\`

Folder containing irrigation-method files.

### `IrrMethFileName`
> **Type:** String · **Default:** `irrmethods.txt`

File listing the irrigation-method input files.

### `WatSourPath`
> **Type:** String · **Default:** `.\\watsour_data\\`

Folder containing water-source input files.

---

## Simulation mode, period and conditions

### `Mode`
> **Type:** Integer · **Default:** `2`

> [!NOTE]
> This is the main switch controlling how irrigation is represented. Modes 1–4 require different supporting inputs; use the linked mode pages below before changing it.

Irrigation simulation mode:

| Value | Meaning |
|---:|---|
| `0` | no irrigation |
| `1` | [USE mode](USE-mode) |
| `2` | [NEED mode](NEED-modes), field-capacity target |
| `3` | [NEED mode](NEED-modes), fixed irrigation amount |
| `4` | [Scheduled irrigation](Scheduled-irrigation-mode): dates and volumes read from file |

### `InitialThetaFlag`
> **Type:** Boolean · **Default:** `false`

If true, the initial soil-moisture condition is read from the files selected through `InitialConditionPath` and `InitialCondition`.

If false, IdrAgra begins with all soils at field capacity and runs a complete 365- or 366-day warm-up period beginning on the simulation start date. The warm-up reuses the corresponding first year of input data before the actual simulation starts.

#### `InitialConditionPath`
> **Type:** String · **Default:** `.\\spatial_data\\`

Path containing the initial soil-moisture maps. Used when `InitialThetaFlag = T`.

#### `InitialCondition`
> **Type:** String · **Default:** `IC_thetaI`

Root used to locate the initial soil-moisture condition files. Used when `InitialThetaFlag = T`.

### `FinalThetaFlag`
> **Type:** Boolean · **Required:** no code default

> [!IMPORTANT]
> This parameter has **no compiled default** and should be set explicitly in `idragra_parameters.txt`.

If true, the final soil-moisture condition is stored in files selected by `FinalConditionPath` and `FinalCondition`, so that it can be reused as an initial condition in a subsequent simulation.

#### `FinalConditionPath`
> **Type:** String · **Default:** `.\\sim_results\\`

Path used for final soil-moisture condition files.

#### `FinalCondition`
> **Type:** String · **Default:** `FC_thetaI`

Root used for final soil-moisture condition files.

### `StartSimulation`
> **Type:** Date · **Default:** `date(29, 2, 1600, 2305507, 0)`

> [!WARNING]
> The compiled value shown above is an internal placeholder, not a useful simulation date. Set the simulation period explicitly for normal runs.

First day of the simulation, in `dd/mm/yyyy` format.

### `EndSimulation`
> **Type:** Date · **Default:** `date(29, 2, 1600, 2305507, 0)`

Last day of the simulation, in `dd/mm/yyyy` format.

### `CapillaryFlag`
> **Type:** Boolean · **Default:** `false`

Whether to enable capillary-rise simulation. When enabled, water-table depth inputs are required; see **Project structure** for the water-table file conventions.

### `SoilUseVarFlag`
> **Type:** Boolean · **Default:** `false`

Whether soil use is allowed to vary between years. When enabled, IdrAgra expects the corresponding yearly land-use and irrigation-method maps.

---

## Meteorology, land use and sowing

### `MeteoStatTotNum`
> **Type:** Integer · **Default:** `1`

Total number of meteorological stations.

### `MeteoStatWeightNum`
> **Type:** Integer · **Default:** `1`

Number of nearest stations used in weighted meteorological and phenological calculations.

### `InterpolateTemperature`
> **Type:** Boolean · **Default:** `true`

Whether simulation cells receive interpolated temperature data (`T`, default and recommended) or the closest station's value (`F`).

### `InterpolateRain`
> **Type:** Boolean · **Default:** `true`

Whether rainfall is interpolated between the selected weather stations.

### `InterpolateHumidity`
> **Type:** Boolean · **Default:** `true`

Whether humidity is interpolated between the selected weather stations.

### `InterpolateWind`
> **Type:** Boolean · **Default:** `true`

Whether wind speed is interpolated between the selected weather stations.

### `InterpolateRadiation`
> **Type:** Boolean · **Default:** `true`

Whether radiation is interpolated between the selected weather stations.

### `SoilUsesNum`
> **Type:** Integer · **Default:** `1`

Number of soil-use classes included in each phenological series.

### `SimulatedSoilUses`
> **Type:** Integer array · **Required:** no code default

> [!IMPORTANT]
> `SoilUsesNum` must appear before this parameter in the file, and the listed IDs must be consistent with the crop/phenology inputs.

IDs of the soil-use classes to simulate. Place `SoilUsesNum` before this setting in the parameter file.

### `RandSowDaysSym`
> **Type:** String · **Default:** `symmetric`

Shape of the sowing-date randomization window.

### `RandSowDaysWind`
> **Type:** Integer · **Default:** `0` · **Unit:** days

Half-width or extent, in days, of the sowing-date randomization window.

### `Repeatable`
> **Type:** Boolean · **Default:** `true`

Use a repeatable random sequence, allowing identical results across equivalent runs.

### `Forecast_day`
> **Type:** Integer · **Default:** `5`

Forecast horizon or reference day used by forecast-related calculations.

---

## Periodic output

### `MonthlyFlag`
> **Type:** String · **Default:** `monthly`

Periodic-output schedule. `monthly` requests monthly output. `WeekDay` and `StartDate` / `EndDate` / `DeltaDate` are inactive unless a weekly or periodic schedule is selected.

### `WeekDay`
> **Type:** String or Integer · **Default:** `monday`

Used only when `MonthlyFlag` selects a weekly schedule.

### `StartDate`
> **Type:** Integer · **Default:** `10`

Used only with a periodic schedule. First day of year (`1...366`) included in the schedule.

### `EndDate`
> **Type:** Integer · **Default:** `100`

Used only with a periodic schedule. Last day of year (`1...366`) included in the schedule.

### `DeltaDate`
> **Type:** Integer · **Default:** `30` · **Unit:** d

Used only with a periodic schedule. Interval between outputs, in days.

---

## Soil-water, runoff and layer parameters

### `01q_eva`
> **Type:** Real · **Default:** `0.575118`

Lower Ksat calibration breakpoint for the evaporative layer. IdrAgra does not calculate these percentiles: the supplied values are used directly to interpolate the irrigation-related percolation-booster coefficients. They affect irrigated simulations (Modes 1–4).

### `09q_eva`
> **Type:** Real · **Default:** `8.026400`

Upper Ksat calibration breakpoint for the evaporative layer.

### `01q_trasp`
> **Type:** Real · **Default:** `0.472116`

Lower Ksat calibration breakpoint for the transpirative layer. As above, this is a direct calibration input rather than a statistic calculated by IdrAgra.

### `09q_trasp`
> **Type:** Real · **Default:** `7.706101`

Upper Ksat calibration breakpoint for the transpirative layer.

### `zEvap`
> **Type:** Real · **Default:** `0.10` · **Unit:** m

Evaporative-layer depth.

### `zRoot`
> **Type:** Real · **Default:** `0.90` · **Unit:** m

Transpirative/root-zone depth.

### `LambdaCN`
> **Type:** Real · **Default:** `0.2` · **Unit:** -

Initial-abstraction ratio used by the Curve Number runoff formulation.

### `lim_prec`
> **Type:** Real · **Default:** `5.0` · **Unit:** mm

Minimum precipitation threshold used by rainfall/runoff calculations.

### `h_maxpond`
> **Type:** Real · **Default:** `0.0D0` · **Unit:** mm

General/out-of-season maximum surface-ponding depth. During the irrigation season, irrigation-method values override this value.

### `fc_ratio`
> **Type:** Real · **Default:** `1.0D0` · **Unit:** -

Field-capacity target multiplier. Used only in Mode 2.

---

## Irrigation season and source files

### `StartIrrSeason`
> **Type:** Integer · **Default:** `91`

Default irrigation-method season start (`1...366`). Values specified by an individual irrigation-method file override this.

### `EndIrrSeason`
> **Type:** Integer · **Default:** `304`

Default irrigation-method season end (`1...366`). Values specified by an individual irrigation-method file override this.

### `WatSources_fn`
> **Type:** String · **Default:** `watsources.txt`

Water-source and irrigation-network input filename. Most source/diversion files are used by Mode 1.

### `mon_sources_i_div_fn`
> **Type:** String · **Default:** `monit_sources_i.txt`

First monitored-source diversion filename.

### `mon_sources_ii_div_fn`
> **Type:** String · **Default:** `monit_sources_ii.txt`

Second monitored-source diversion filename.

### `int_reuse_div_fn`
> **Type:** String · **Default:** `int_reuse.txt`

Internal-reuse input filename.

### `cr_sources_list_fn`
> **Type:** String · **Default:** `cr_sources.txt`

Collective runtime-source list filename.

### `IrrDistr_list_fn`
> **Type:** String · **Default:** `irr_districts.txt`

Irrigation-district settings filename.

### `sched_irr_fn`
> **Type:** String · **Default:** `scheduled_irrigation.txt`

Scheduled-irrigation filename used by Mode 4. See [Scheduled irrigation mode](Scheduled-irrigation-mode).

---

## Output controls

The following switches determine which output files IdrAgra writes. See [Simulation outputs](Simulation-outputs) for filenames and interpretation.

> [!TIP]
> For a compact parameter file, set the broad group switches first (`prt_all`, `prt_step`, `prt_annual`, `prt_yield`, `prt_debug`, `prt_cell_all`) and then override individual outputs below them only where needed. Because group switches act in file order, keep the group settings before the individual switches they are meant to control.

### Output groups

#### `prt_all`
> **Type:** String · **Default:** `y`

Master switch for the complete standard output set (`y`/`n`). Individual switches below can be used to enable selected outputs when `prt_all = n`.

#### `prt_annual`
> **Type:** String · **Default:** `y`

Print annual summaries.

#### `prt_yield`
> **Type:** String · **Default:** `y`

Print crop-yield output.

### Periodic map outputs

#### `prt_stp_irr`
> **Type:** String · **Default:** `y`

Periodic irrigation output.

#### `prt_stp_cap_rise`
> **Type:** String · **Default:** `y`

Periodic capillary-rise output.

#### `prt_stp_deep_perc`
> **Type:** String · **Default:** `y`

Periodic deep-percolation output.

#### `prt_stp_et_act`
> **Type:** String · **Default:** `y`

Periodic actual-evapotranspiration output.

#### `prt_stp_et_pot`
> **Type:** String · **Default:** `y`

Periodic potential-evapotranspiration output.

### Additional output-group switches

#### `prt_step`
> **Type:** String · **Default:** `y`

Enable standard periodic output group.

#### `prt_debug`
> **Type:** String · **Default:** `n`

Enable debug output group.

#### `prt_cell_all`
> **Type:** String · **Default:** `n`

Enable all selected-cell output groups.

### Remaining periodic map outputs

#### `prt_stp_rain`
> **Type:** String · **Default:** `y`

Periodic rainfall output.

#### `prt_stp_transp_act`
> **Type:** String · **Default:** `y`

Periodic actual-transpiration output.

#### `prt_stp_transp_pot`
> **Type:** String · **Default:** `y`

Periodic potential-transpiration output.

#### `prt_stp_irr_loss`
> **Type:** String · **Default:** `y`

Periodic irrigation-loss output.

#### `prt_stp_irr_nm_priv`
> **Type:** String · **Default:** `y`

Periodic private/unmonitored irrigation component.

#### `prt_stp_irr_nm_col`
> **Type:** String · **Default:** `y`

Periodic collective/unmonitored irrigation component.

#### `prt_stp_runoff`
> **Type:** String · **Default:** `y`

Periodic runoff output.

### Debug map outputs

#### `prt_dbg_eva_act`
> **Type:** String · **Default:** `n`

Debug actual-evaporation output.

#### `prt_dbg_eff_rain`
> **Type:** String · **Default:** `n`

Debug effective-rainfall output.

#### `prt_dbg_perc1`
> **Type:** String · **Default:** `n`

Debug Layer I percolation output.

#### `prt_dbg_perc2`
> **Type:** String · **Default:** `n`

Debug Layer II percolation output.

#### `prt_dbg_h_soil1`
> **Type:** String · **Default:** `n`

Debug Layer I soil-water-state output.

#### `prt_dbg_h_soil2`
> **Type:** String · **Default:** `n`

Debug Layer II soil-water-state output.

### Annual map outputs

#### `prt_yr_rain`
> **Type:** String · **Default:** `y`

Annual precipitation output.

#### `prt_yr_rain_crop_season`
> **Type:** String · **Default:** `y`

Annual crop-season precipitation output.

#### `prt_yr_irr`
> **Type:** String · **Default:** `y`

Annual irrigation output.

#### `prt_yr_irr_loss`
> **Type:** String · **Default:** `y`

Annual irrigation-loss output.

#### `prt_yr_eva_act_crop_season`
> **Type:** String · **Default:** `y`

Annual actual soil evaporation during crop periods.

#### `prt_yr_eva_pot_crop_season`
> **Type:** String · **Default:** `y`

Annual potential soil evaporation during crop periods.

#### `prt_yr_transp_act`
> **Type:** String · **Default:** `y`

Annual actual-transpiration output.

#### `prt_yr_transp_pot`
> **Type:** String · **Default:** `y`

Annual potential-transpiration output.

#### `prt_yr_runoff`
> **Type:** String · **Default:** `y`

Annual runoff output.

#### `prt_yr_net_flux_gw`
> **Type:** String · **Default:** `y`

Annual net groundwater-flux output.

#### `prt_yr_total_eff`
> **Type:** String · **Default:** `y`

Annual total-efficiency output.

#### `prt_yr_n_irr_events`
> **Type:** String · **Default:** `y`

Annual irrigation-event-count output.

#### `prt_yr_h_irr_mean`
> **Type:** String · **Default:** `y`

Annual mean irrigation-event-depth output.

#### `prt_yr_biomass_pot`
> **Type:** String · **Default:** `y`

Annual potential-biomass output.

#### `prt_yr_yield_pot`
> **Type:** String · **Default:** `y`

Annual potential-yield output.

#### `prt_yr_yield_act`
> **Type:** String · **Default:** `y`

Annual actual-yield output.

#### `prt_yr_T_act_sum`
> **Type:** String · **Default:** `y`

Annual actual-transpiration stage/crop summary output.

#### `prt_yr_T_pot_sum`
> **Type:** String · **Default:** `y`

Annual potential-transpiration stage/crop summary output.

#### `prt_yr_f_WS_stage`
> **Type:** String · **Default:** `y`

Annual stage-specific water-stress factor output.

#### `prt_yr_f_WS`
> **Type:** String · **Default:** `y`

Annual water-stress factor output.

#### `prt_yr_f_HS`
> **Type:** String · **Default:** `y`

Annual heat-stress factor output.

#### `prt_yr_f_HS_sum`
> **Type:** String · **Default:** `y`

Annual cumulative heat-stress output.

### Annual debug outputs

#### `prt_yr_dbg_eva_act_tot`
> **Type:** String · **Default:** `n`

Annual debug actual-evaporation total.

#### `prt_yr_dbg_rain_eff`
> **Type:** String · **Default:** `n`

Annual debug effective-rainfall total.

#### `prt_yr_dbg_iter1`
> **Type:** String · **Default:** `n`

Annual Layer I iteration/debug output.

#### `prt_yr_dbg_iter2`
> **Type:** String · **Default:** `n`

Annual Layer II iteration/debug output.

### Selected-cell and diagnostic outputs

#### `prt_cell_convergence`
> **Type:** String · **Default:** `n`

Selected-cell convergence diagnostic output.

#### `prt_cell_evaporation`
> **Type:** String · **Default:** `n`

Selected-cell evaporation diagnostic output.

#### `prt_cell_runoff`
> **Type:** String · **Default:** `n`

Selected-cell runoff diagnostic output.

#### `prt_cell_et0`
> **Type:** String · **Default:** `n`

Selected-cell/station reference-evapotranspiration output.

#### `prt_debug_out`
> **Type:** String · **Default:** `n`

Additional debug output switch.

#### `prt_init_cond`
> **Type:** String · **Default:** `n`

Initial-condition output switch.

---

## DTx settings (deprecated)

> [!WARNING]
> DTx support is incomplete and retained mainly for compatibility/experimental use. Keep the full DTx block when using it; the current code does not provide safe defaults for every internal DTx dimension.

> **Deprecated / incomplete:** Keep all values in this block even when `DTxMode = none`, because the current code does not provide safe defaults for every internal DTx dimension.

### `DTxMode`
> **Type:** String · **Default:** `none`

Experimental DTx calculation mode:

| Value | Behaviour |
|---|---|
| `none` | disable DTx calculations |
| `analysis` | accumulate samples and fit gamma-distribution parameters |
| `application` | export current-run accumulated deficit maps; despite its name, it does **not** load or apply relationships from analysis |

### `DTxNumXs`
> **Type:** Integer · **Required:** no code default

Number of DTx integration periods listed in `DTx_x`.

### `DTx_x`
> **Type:** Integer array · **Required:** no code default · **Unit:** days

Integration periods in days. For example, `DT10` represents the transpirative deficit accumulated over 10 days.

### `DTxDeltaDate`
> **Type:** Integer · **Required:** no code default · **Unit:** days

Interval, in days, between DTx calculations.

### `DTxDelayDays`
> **Type:** Integer · **Required:** no code default · **Unit:** days

Delay, in days from the start of the year, before DTx calculations begin.

### `DTxMinCard`
> **Type:** Integer · **Default:** `0`

Minimum sample cardinality required for a valid estimate in analysis mode.
