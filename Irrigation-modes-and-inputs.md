# Irrigation modes and inputs

> **Review note:** This page is an LLM-written practical summary of the 2025 technical manual. Mode selection and input names were checked against the current IdrAgra code; the guidance should still be reviewed by a model maintainer.

Set the irrigation strategy with `Mode` in `idragra_parameters.txt` (see [Parameter reference](IdrAgra-parameters-guide)):

| Mode | Strategy | Use it when... |
|---:|---|---|
| 0 | No irrigation | You want a rainfed simulation with no irrigation applications. |
| 1 | [USE](USE-mode) | Irrigation is limited by water-source availability and delivery through irrigation units. |
| 2 | [NEED: field-capacity target](NEED-modes) | You want IdrAgra to estimate the depth needed to replenish soil moisture. |
| 3 | [NEED: fixed depth](NEED-modes) | You want soil moisture to trigger a fixed application depth. |
| 4 | [Scheduled irrigation](Scheduled-irrigation-mode) | You have dated irrigation instructions for irrigation units. |

Mode 0 requires no irrigation maps or method files. The crop and soil-water balance still run, so it can be used to represent rainfed conditions or compare irrigated and non-irrigated scenarios.

## Irrigation methods

Modes 1–4 use irrigation-method files stored in `IrrMethPath`. `IrrMethFileName` identifies the list of available methods, and `irr_meth.asc` assigns a method ID to each irrigated cell. If `SoilUseVarFlag` is enabled, use `irr_meth_<year>.asc` instead. See [Parameter reference](IdrAgra-parameters-guide) for these settings.

The list file contains `IrrMethNum`, followed by a `List` block with one filename per method. Each method file can contain:

| Setting | What the user controls |
|---|---|
| `Id` | method ID used in the irrigation-method map |
| `Qwat` or `Qadaq` | fixed application depth in mm |
| `fw` | fraction of the soil surface wetted |
| `K_stress` or `irr_th_mn` | soil-moisture threshold for collective or monitored supply |
| `K_stresswells` or `irr_th_unm` | soil-moisture threshold for private supply |
| `Min_a`, `Max_a`, `Min_b`, `Max_b` | limits for the post-irrigation percolation response |
| `InterceptionFlag` | whether irrigation is applied above the crop canopy |
| `a`, `b`, `c` | application-loss coefficients |
| `irr_starts`, `irr_ends` | optional method-specific irrigation season |
| `h_maxpond` | maximum ponding depth in mm |
| `1` ... `24` | fraction of the daily application assigned to each hour |

If a method does not provide its own season, IdrAgra uses `StartIrrSeason` and `EndIrrSeason`. See [Flooded rice](Flooded-rice) for the additional role of ponding depth in paddy fields.

## Inputs by mode

| Input | 0 | [1](USE-mode) | [2](NEED-modes) | [3](NEED-modes) | [4](Scheduled-irrigation-mode) |
|---|:---:|:---:|:---:|:---:|:---:|
| Irrigation-method list and files | — | ✓ | ✓ | ✓ | ✓ |
| `irr_meth.asc` or yearly variants | — | ✓ | ✓ | ✓ | ✓ |
| `irr_units.asc` | — | ✓ | — | — | ✓ |
| `conv_eff.asc` | — | ✓ | — | — | ✓ |
| `appl_eff.asc` or yearly variants | — | — | ✓ | — | ✓ |
| Water-source and district files | — | ✓ | — | — | — |
| Scheduled-irrigation file | — | — | — | — | ✓ |

The detailed mode pages explain what each input represents. See [Project structure](Project-structure#spatial-ascii-grids) for the complete spatial-file inventory.
