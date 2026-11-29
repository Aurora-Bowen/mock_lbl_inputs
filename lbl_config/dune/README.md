# DUNE inputs

Status: work in progress. Far-detector chain: TDR flux and GLoBES response
(arXiv:2103.04797v2), GENIE AR23 events on argon, GUNDAM oscillation fit.

## Requirements

The scripts do not set up any software. Before running them, put the tools on
`PATH` and set the variables below, as for the HK scripts (top-level `README.md`).

| what | needed by | how the scripts find it |
|---|---|---|
| ROOT (with ACLiC) | every script | `root`, `root-config` on `PATH` |
| GENIE 3 with the AR23 tune `AR23_20i_00_000` | `rates.sh` (`gspl2root`), `gen.sh` (`gevgen`), `xsec.sh` (`gmkspl`, `gspladd`) | executables on `PATH`; `GENIE` = the GENIE directory whose `config/` holds the tune and generator-list files (`rates.sh` reads `$GENIE/config/...`) |
| the official GENIE AR23 spline package | `rates.sh` (`-x`), `gen.sh` | downloaded by `scripts/dune/get_xsec.sh`; `gen.sh` reads the file from `xsec_file` |
| NUISANCE built with GENIE support | `flat.sh` | `PrepareGENIE` and `nuisflat` on `PATH`, in the same GENIE and ROOT environment that generated the events |
| GUNDAM with NuOscillator (tabulated oscillator library) | the fit, in the `gundam_lbl_config` repository | `gundamFitter` on `PATH`; `NUOSCILLATOR_ROOT` = the NuOscillator installation holding `lib/libTabulatedNuOscillator.so` |
| curl, sha256sum, tar with bzip2 | `get_xsec.sh` | on `PATH` |

Variables read by the scripts:

| variable | meaning | read by |
|---|---|---|
| `working_dir` | this repository | `gen.sh`, `flat.sh`, `recon.sh`, `select.sh`, `make_covariances.sh` |
| `data_dir` | where the generated files go (a `data_dir` of its own, not the HK one) | the same scripts, and the GUNDAM configuration |
| `xsec_file` | the spline file `gxspl-NUsmall.xml` of the official package | `gen.sh` |
| `GENIE` | the GENIE directory with `config/` | `rates.sh` |
| `genie_tune`, `rates_file` | optional, another tune (see "Selecting the GENIE tune") | `rates.sh`, `gen.sh`, `recon.sh` |

`rates.sh`, `uniform_flux.sh` and `convert_response.sh` run from the repository
root and take their paths as options. Every script checks what it needs at the
start and stops with a message that names what is missing. No script submits
batch jobs; on a cluster, wrap each call in your own job script.

## The chain in order

| step | script | reads | writes |
|---|---|---|---|
| 1 | `scripts/dune/get_xsec.sh -d <dir>` | SciSoft index page | `<dir>/genie_xsec-...tar.bz2`, `SHA256SUMS.txt`, the extracted package |
| 2 | `scripts/dune/rates.sh -x $xsec_file -d <dir>` | spline file, `tdr2017/flux/*_uniform.root`, `gen/dune/samples.txt` | `<dir>/xsec_<flavour>[_CC].root`, `gen/dune/rates.tsv` |
| 3 | `scripts/dune/gen.sh [sample]` | `gen/dune/samples.txt`, flux, `$xsec_file` | `$data_dir/genie/<sample>/<sample>.ghep.root`, `input-flux.root` |
| 4 | `scripts/dune/flat.sh [sample]` | GHEP file, `input-flux.root` | `$data_dir/<stem>_flattree.root` |
| 5 | `scripts/dune/recon.sh [sample]` | flat tree, `gen/dune/rates.tsv`, `tdr2017_response.root`, `channels.tsv`, `rules.tsv` | `$data_dir/<stem>_fakerecon.root` |
| 6 | `scripts/dune/select.sh` | the 16 fakerecon files | `$data_dir/fakeselect_{FHC,RHC}.root`, `$data_dir/parameters/oscProb/grid_DUNE.root` |
| 7 | `scripts/dune/make_covariances.sh` | (values in `src/dune/MakeOscCov.C`) | `$data_dir/parameters/oscProb/oscCovDUNE.root` |
| 8 | GUNDAM, `gundam_lbl_config` repository | `$data_dir/fakeselect_{FHC,RHC}.root`, `$data_dir/parameters/oscProb/{oscCovDUNE,grid_DUNE}.root` | fit output |

`gen/dune/rates.tsv` is committed, so step 2 is needed only to reproduce it or for
another tune. `scripts/init_data_dir.sh` (shared with HK) makes the
sub-directories of `$data_dir`, including `parameters/oscProb/`, which steps 6
and 7 need.

Example, with ROOT, GENIE, NUISANCE (with GENIE) and GUNDAM already on `PATH`:

```bash
export working_dir=/path/to/mock_lbl_inputs
export data_dir=/path/to/dune_data
export GENIE=/path/to/GENIE                    # the directory holding config/
export NUOSCILLATOR_ROOT=/path/to/NuOscillator # holding lib/libTabulatedNuOscillator.so
cd $working_dir

scripts/dune/get_xsec.sh -d /path/to/xsec
export xsec_file=/path/to/xsec/genie_xsec/v3_06_00/NULL/AR2320i00000-k250-e1000/data/gxspl-NUsmall.xml
# optional: scripts/dune/rates.sh -x $xsec_file -d /path/to/rates_work   (rates.tsv must be moved away first)

scripts/init_data_dir.sh
for i in $(seq 0 15); do                       # one sample per call; run them as parallel jobs
  scripts/dune/gen.sh $i && scripts/dune/flat.sh $i
done
scripts/dune/recon.sh
scripts/dune/select.sh
scripts/dune/make_covariances.sh

cd /path/to/gundam_lbl_config                  # branch dune-fd
gundamFitter -c config_dune.yaml -d -t 8 -o outputs/dune/prefit/gundamFitter_prefit.root
```

## Source

`tdr2017/` holds the ancillary files of arXiv:2103.04797v2, downloaded
2026-11-09 from arxiv.org. The paper states the fluxes were produced with
G4LBNF v3r5p4 for the optimized engineered beam design used in the DUNE TDR.
The same version string (`v3r5p4`, `OptimizedEngineeredNov2017`) appears in the
GLoBES flux file names in `tdr2017/globes_config/flux/`, which are
byte-identical to the FD `*_globes.txt` files in `tdr2017/flux/`.

Checksums of every downloaded file are in `tdr2017/SHA256SUMS.txt` (paths relative to `tdr2017/`).

## Layout

    tdr2017/flux/            flux_dune_{neutrino,antineutrino}_{ND,FD}.root
                             flux_dune_{neutrino,antineutrino}_{ND,FD}_globes.txt
                             flux_dune_{neutrino,antineutrino}_FD_uniform.root (derived, see below)
    tdr2017/globes_config/   GLoBES configuration tree, unmodified
    tdr2017/SHA256SUMS.txt

## Flux ROOT histograms

- Bin content is the per-bin integrated flux in nu/m^2/POT, with variable bin
  width: 0.125 GeV up to 8 GeV, 0.5 GeV up to 20 GeV, 2 GeV up to 118 GeV.
  Verified by comparing the plain sum of `numu_flux` in
  `flux_dune_neutrino_FD.root` with the integral of the numu column of the
  matching GLoBES flux file (ratio 1.000000). Do not multiply by bin width.
- Only the `*_flux` histograms are used. `*_fluxosc` and `*_eventrate*` are not
  used because their oscillation parameters and units are not documented.
- Flux locations: near detector (ND) 574 m and far detector (FD) 1297 km
  downstream of the start of Horn 1.

### Uniform-bin FD copies (`flux_dune_*_FD_uniform.root`)

`tdr2017/flux/flux_dune_neutrino_FD_uniform.root` (FHC) and
`tdr2017/flux/flux_dune_antineutrino_FD_uniform.root` (RHC) hold `numu_flux`,
`numubar_flux`, `nue_flux` and `nuebar_flux` of the matching FD file on 944 bins
of 0.125 GeV over 0-118 GeV (`TH1D(name, title, 944, 0., 118.)`, original title
and axis titles). Each original bin's content is divided equally among the 1, 4
or 16 new bins that cover it, so the content is still the per-bin integrated
flux in nu/m^2/POT.

Why. `gevgen ... ,NOWIDTH` samples the original variable-width histograms
correctly, but NUISANCE does not: `nuisflat` sets
`fScaleFactor = EventHist.Integral("width") / N / FluxHist.Integral("width")`
(`src/MCStudies/GenericFlux_Vectors.cxx`, `app/PrepareGENIE.cxx`), which treats
the content as a density. On uniform bins the width cancels between the event
and flux histograms. The HK chain uses uniform-bin flux files for the same
reason (`lbl_config/hk/t2kflux_2020_*_uniform.root`).

How. `scripts/dune/uniform_flux.sh` (from the repository root, ROOT set up) checks
the sha256 of the two FD inputs against `tdr2017/SHA256SUMS.txt` and runs
`src/dune/MakeUniformFlux.C` on each; it refuses to overwrite an output. The
macro exits non-zero unless, for every histogram: every original edge is on the
0.125 GeV grid (0 to 118 GeV); underflow and overflow are 0; for every original
bin the sum of its new bins equals its content (relative difference < 1e-12);
the total is unchanged (< 1e-12); the output has fixed bins
(`IsVariableBinSize()` false). All checks pass: the original bins split into
64 x 1, 24 x 4 and 49 x 16 new bins, the largest per-bin relative difference
is 4.7e-16 and the largest total relative difference 1.2e-14.

The two files are derived, so they are not in `tdr2017/SHA256SUMS.txt`. sha256:

    8c7ef6cc226bff9a1c35fa9aea8992ba94c54b25845f2a6002e1123dcce3be53  flux/flux_dune_neutrino_FD_uniform.root
    1a0e7da89ffb7d3260d50c4c41c31aa748f6b0625be50d51e93f3a46c21472fb  flux/flux_dune_antineutrino_FD_uniform.root

## GLoBES-format flux text files (`*_globes.txt`)

Units nu/GeV/m^2/POT, 7 columns: energy at bin centre, nue, numu, nutau,
nuebar, numubar, nutaubar; 0.25 GeV steps.

## globes_config/

Kept unmodified as the source of the far-detector smearing matrices and
post-smearing efficiencies. GLoBES itself is not used by this repository.

## Citation

DUNE requests that these files be cited as arXiv:2103.04797 and
Eur. Phys. J. C 80, 978 (2020), arXiv:2006.16043.

## Sept 2021 flux (sept2021/)

Status: added for comparison; the choice of production flux (TDR Nov 2017 or
Sept 2021) is pending.

### Source

- Page: https://glaucus.crc.nd.edu/DUNEFluxes/, entry "Optimized 3-horn Design
  with 1.5 m target and fully engineered Horns (Sept 2021)". The page states
  120 GeV protons and 1.1e21 POT per year at 1.2 MW.
- The 4 files were downloaded manually from the page's Box links on 2026-11-09
  and are kept unmodified with their original names in `sept2021/flux/`.
  Checksums: `sept2021/SHA256SUMS.txt` (paths relative to `sept2021/`).
- Generator version `v3r5p10` and physics list `QGSP_BERT`, as given in the
  file names (`histos_g4lbne_v3r5p10_QGSP_BERT_OfficialEngDesignSept2021_*`).
- Each file has a `MC_Parameters` tree with potperfile = 1000000, nfiles = 101,
  total_pot = 101000000. It has no detector-location field.

### File mapping

| file (`sept2021/flux/histos_g4lbne_v3r5p10_QGSP_BERT_OfficialEngDesignSept2021_...`) | mode | detector | TDR counterpart (`tdr2017/flux/`) |
|---|---|---|---|
| `..._neutrino_DUNEFD_fastmc.root`     | FHC | FD | `flux_dune_neutrino_FD.root` |
| `..._antineutrino_DUNEFD_fastmc.root` | RHC | FD | `flux_dune_antineutrino_FD.root` |
| `..._neutrino_DUNEND_fastmc.root`     | FHC | ND | `flux_dune_neutrino_ND.root` |
| `..._antineutrino_DUNEND_fastmc.root` | RHC | ND | `flux_dune_antineutrino_ND.root` |

The files have the same 36 histogram names, axis titles and binning as the TDR
files (137 bins over 0-118 GeV; width 0.125 GeV up to 8 GeV, 0.5 GeV up to 20 GeV,
2 GeV up to 118 GeV). Only the `*_flux` histograms are used, as for the TDR files.

### Units

`*_flux` bin content is the per-bin integrated flux in nu/m^2/POT, the same
convention as the TDR files (no GLoBES file exists for this flux, so this was
established from the ROOT files alone):

- at the 8 and 20 GeV width changes the bin content jumps by about the width
  ratio (4) while content/width stays continuous, as in the TDR files;
- the bin-by-bin ratio Sept2021/TDR does not jump by the width ratio at those
  energies;
- the y-axis title is "Unosc ... / m^{2} / POT", and the summed FD FHC
  `numu_flux` is 1.529036e-10, against 1.547952e-10 for TDR (ratio 0.988).

### Locations

The documentation page states that histogram files typically contain ND at
574 m and FD at 1297 km downstream of the start of Horn 1. The files do not
record the location, and nothing more is claimed here for this design.

### Citation

The page's FAQ asks users to cite the DUNE TDR Physics Volume
(arXiv:2002.03005) and the webpage https://glaucus.crc.nd.edu/DUNEFluxes/.

## Far-detector response (tdr2017_response.root)

`tdr2017/tdr2017_response.root` holds the TDR far-detector response from
`tdr2017/globes_config/` (top file `DUNE_GLoBES.glb` and everything it includes)
in a layout that does not need GLoBES. It is produced by
`scripts/dune/convert_response.sh` (runs `src/dune/ConvertGlobesResponse.C` from
the repository root), which reads the AEDL files as plain text. The same run
writes `tdr2017/channels.tsv` (one row per GLoBES channel) and `tdr2017/rules.tsv`
(one row per (rule, channel) term), each with the `file:line` source of every
row. No flux is stored here: the flux stays in the `flux/` folders, so the
response does not depend on the flux version.

### Object layout

| path | type | content |
|---|---|---|
| `smearing/<energy_name>` (16) | TH2D, x: 99 true-energy sampling bins, y: 80 reconstructed-energy bins | matrix element (reco bin i, sampling point k) exactly as in `smr/<name>.txt`; bins outside the row's k_low..k_high are 0 |
| `efficiency/<FHC\|RHC>/<channel>` (16 + 16) | TH1D, 80 reconstructed-energy bins | the `@post_smearing_efficiencies` list of that channel |
| `xsec/<CC\|NC>/<flavour>` (2 x 6) | TGraph, 75 points | x = 10^(log10 E) [GeV], y = sigma/E as tabulated in `xsec/xsec_cc.dat` / `xsec_nc.dat`; reference only (see the title) |
| `meta/` | TNamed | `source`, `converter`, `git_commit`, `globes_version`, `sha256` (every input file read, from `tdr2017/SHA256SUMS.txt`), `reco_binning`, `true_binning`, `reco_edges`, `true_edges` |
| `meta/globals/`, `meta/constants/` | TNamed | every `$` setting and every constant from `definitions.inc` (value, source line; for constants, where they are used) |
| `meta/nuflux/`, `meta/cross/`, `meta/rule/`, `meta/sys/` | TNamed | the full text of each flux, cross-section, rule and systematic definition with source lines |

Object names are the GLoBES names without the `#`/`%` prefix (for example
`#app_nue_sig` -> `smearing/app_nue_sig`, channel `#FHC_app_osc_nue` ->
`efficiency/FHC/FHC_app_osc_nue`). The FHC/RHC directory is the beam mode of
the channel's flux definition (`#flux_FHC` or `#flux_RHC`, `flux/Beam.inc:17,24`).
Flavour names in `xsec/` follow the GLoBES column order (nue, numu, nutau,
nuebar, numubar, nutaubar).

### Binning found in the files

- Reconstructed energy: 80 bins from `$emin = 0.0` and `$binsize`
  (`DUNE_GLoBES.glb:32,34`; `$bins` is not set): 64 x 0.125 GeV (0-8),
  2 x 1 GeV (8-10), 5 x 2 GeV (10-20), 9 x 10 GeV (20-110). The widths add up to `$emax = 110.0`.
- True energy: 99 sampling bins from `$sampling_min = 0.0` and
  `$sampling_stepsize` (`DUNE_GLoBES.glb:37,39`): 80 x 0.125 GeV (0-10),
  10 x 1 GeV (10-20), 9 x 10 GeV (20-110). The widths add up to `$sampling_max = 110.0`.
- Every matrix has 80 rows {k_low, k_high, values}, separated by `:` and ended by `;`;
  every row covers k = 0..98 (99 values). All 30 efficiency lists used by channels have 80 values in [0, 1].

### Verification

- The converter prints its consistency checks (row count = bins, values per row =
  k_high - k_low + 1, k range, column sums, efficiency lengths and range,
  cross-section table shape, sha256 coverage); all pass.
- The ROOT file was dumped to text at full double precision and compared,
  value by value, with an independent parser written in Python
  (standard library only, not in this repository): 16 x 8282 matrix bins,
  32 x 82 efficiency bins and 12 x 150 cross-section values agree exactly
  (maximum difference 0); bin edges agree exactly; `channels.tsv` and
  `rules.tsv` agree field by field; the 59 sha256 sums in `meta/sha256` equal
  `SHA256SUMS.txt` and the files.

### Open items

- The AEDL has no polarity or horn-current keyword in the flux definitions.
  FHC/RHC is taken from the definition identifiers `#flux_FHC` / `#flux_RHC`.
  It agrees with the `@time` constants (`NUTIME` / `NUBARTIME`) and with the
  flux tables (the `#flux_FHC` file is numu-dominated, the `#flux_RHC` file
  numubar-dominated, taking the columns in GLoBES order).
- The cross-section column order, the polarity codes `+`/`-`, the flavour codes
  `e`/`m`/`t` and the `NOSC_` prefix follow GLoBES manual conventions; the AEDL
  files themselves do not define them. The nutau and nutaubar columns are zero
  in both tables. Whether sigma/E is per nucleon or per nucleus is not
  established, so `xsec/` is for reference only.
- Column sums of the matrices (sum over reconstructed bins at a fixed sampling point) are 1
  within 1e-5 except: sampling bins with no entries at all (sum 0; 2 to 31 per
  matrix: the lowest sampling bins, up to 3.375 GeV for the tau matrices, and
  the 10 GeV bins above 60-90 GeV; `app_nuebar_bkg` also at 0.875-1 and
  2.125-2.25 GeV); 50-60 and 70-80 GeV in `dis_NC_bkg`, `dis_aNC_bkg`, `app_NC_bkg`,
  `app_aNC_bkg` (0.999986-0.999989); 7.5-7.625 GeV in `app_numubar_bkg` (1.00001).
  The values are stored as they are.
- Name asymmetries in the AEDL, kept as they are: `#FHC_app_bkg_nubarNC` uses
  energy `#app_NC_bkg` (`DUNE_GLoBES.glb:115`) while `#RHC_app_bkg_nubarNC` uses
  `#app_aNC_bkg` (`:169`); both `*_dis_bkg_nubarNC` channels use
  `%post_dis_*_NC_bkg` (`:206`, `:240`). The NC and aNC files of each pair have
  identical values, so this changes no number.
- Not referenced by any include: `eff/post_app_FHC_anuNC_bkg.txt` (defines
  `%app_FHC_anuNC_bkg` with 71 values, not 80), `eff/post_dis_FHC_aNC_bkg.txt`,
  `eff/post_dis_RHC_aNC_bkg.txt`. The lists `%eng` (160 values), `%sbc` and `%bc`
  (`DUNE_GLoBES.glb:58-61`) are defined but not used.
- How GLoBES places a sampling point inside its stepsize interval is GLoBES-internal
  and is not established here; the TH2D x axis uses the stepsize intervals as bins.
- `$filter_state = 0`, `$filter_value`, `$target_mass = LAMASS` (40), the
  `@norm`/`@power`/`@time` of the fluxes and the rules' `@energy_window = 0.5 : 18.0`
  and systematics are recorded in `meta/` only; nothing in the histograms depends on them.

## Production choices

### Far-detector flux

The production FD flux is the TDR (Nov 2017) flux in `tdr2017/flux/`. The
Sept 2021 flux in `sept2021/flux/` is kept for comparison studies.

Reason. A pre-registered rule was tested: within 0.5-8 GeV reconstructed
energy, the composition distance D_flux between the two fluxes must not exceed
the distance D_ref that oscillation-parameter changes already produce
(delta = -pi/2, +pi/2, sin^2 theta23 = 0.4197 against NuFit 4.0 NO), in the bins
holding most signal events. It failed for three of the four signal samples.
Share of signal events in bins with D_flux > D_ref:

| rule | share |
|---|---|
| nue_app | 60 % |
| nuebar_app | 38 % |
| numu_dis | 62 % |
| numubar_dis | 98 % |

The bound on the relative change of the post-smearing signal efficiencies is
nevertheless small: D_flux/epsilon averages 1.6-3.8 % and is at most 5.7 % over
the bins holding 90 % of each signal channel's events.

### nu_tau CC backgrounds

nu_tau CC backgrounds are included: nu_tau events are generated with GENIE
AR23 and folded through the nu_tau smearing matrices and post-smearing
efficiencies shipped with arXiv:2103.04797. The GLoBES cross-section files of
that release set the nu_tau and nu_tau-bar columns to zero
(`xsec/CC/nutau`, `xsec/CC/nutaubar` in `tdr2017_response.root`), so the GLoBES
configuration itself produces no nu_tau events. The folding code will have a
switch to exclude them for direct comparison with the GLoBES configuration.

The nu_tau part of the response was checked (all numbers from
`tdr2017_response.root`, `channels.tsv`, `rules.tsv`):

| matrix | first non-zero true-energy column | non-zero columns | column sums above it |
|---|---|---|---|
| `app_nutau_bkg` | 2.625-2.75 GeV | 76 of 99 (up to 80-90 GeV) | 1 within 5e-6; 90-110 GeV empty |
| `dis_nutau_bkg` | 2.625-2.75 GeV | 76 of 99 (up to 80-90 GeV) | 1 within 7e-6; 90-110 GeV empty |
| `app_nutaubar_bkg` | 3.375-3.5 GeV | 68 of 99 (up to 60-70 GeV) | 1 within 5e-6; 70-110 GeV empty |
| `dis_nutaubar_bkg` | 3.375-3.5 GeV | 68 of 99 (up to 60-70 GeV) | 1 within 5e-6; 70-110 GeV empty |

There are 8 nu_tau channels (`final_flavour` = t), each in exactly one rule as a
background with coefficient 1.0: `FHC_app_bkg_nutau(bar)` in `nue_app`,
`RHC_app_bkg_nutau(bar)` in `nuebar_app`, `FHC_dis_bkg_nutau(bar)` in `numu_dis`,
`RHC_dis_bkg_nutau(bar)` in `numubar_dis` (energy window 0.5-18 GeV). Their
post-smearing efficiencies are non-zero over reconstructed energies from
0-0.25 GeV up to 60-100 GeV, with maxima between 0.17 and 1.0. Above the first
non-zero column every column is normalised, so the nu_tau response is usable
above those energies. True nu_tau(bar) energy below 2.625 (3.375) GeV has no
column and would be lost.

## Known response limitations

- Empty true-energy columns (column sum 0): `app_nuebar_bkg` at 0-0.5,
  0.875-1 and 2.125-2.25 GeV (7-12 % of the nuebar flux falls there);
  0-0.125 GeV in the numu/numubar matrices (`app_numu_bkg`, `dis_numu_sig`,
  `app_numubar_bkg`, `dis_numubar_sig`); above 60-90 GeV in most matrices.
- The migrations (smearing matrices) and efficiencies come from the TDR
  simulation with GENIE 2.12.10. Using AR23 changes the rates and the channel
  composition but not the migrations; this matters most for nu_tau.

## Splines

### Production: official GENIE AR23 spline package

The production cross-section splines are the official SciSoft package
`genie_xsec-3.06.00-noarch-AR2320i00000-k250-e1000.tar.bz2`
(https://scisoft.fnal.gov/scisoft/packages/genie_xsec/v3_06_00/, listed 2025-01-19,
448998203 bytes). It contains tune AR23_20i_00_000 with the Default generator list,
250 log-spaced knots from 0.01 to 1000 GeV, and all six flavours.

sha256 `f435a98f5d491a181333f27a9a0b675cb94c326770447b0e98d5190983962dd0`
(recorded at the first download, 2026-11-10; SciSoft publishes no checksum file).

```bash
scripts/dune/get_xsec.sh -d <dir>            # download link taken from the index page
# -> <dir>/genie_xsec/v3_06_00/NULL/AR2320i00000-k250-e1000/data/gxspl-NUsmall.xml
```

The script records and checks the sha256 and refuses to overwrite anything. If
`<dir>` already holds the tarball (for example copied in by hand), it checks the
sha256 and extracts it without downloading. Use `gxspl-NUsmall.xml`, which is the
file the package's own `ups` table points to:

- 51 targets, Ar40 (1000180400) for all of 12, -12, 14, -14, 16 and -16 (102-110
  splines per flavour);
- every spline has 250 knots up to 1000 GeV, and the file declares only tune
  AR23_20i_00_000.

`gxspl-NUbig.xml.gz` has 127 targets and the same Ar40 content.

Compatibility. The package is labelled GENIE 3.06.00; the production used a later
GENIE 3 release with it. Evidence that they are compatible:

- `gspl2root -p 14 -t 1000180400 --tune AR23_20i_00_000` loads `gxspl-NUsmall.xml`
  with no missing-spline warning and no splines created; it writes 133 graphs for
  nu_mu + Ar40.
- The official `NievesQELCCPXSec/ZExp` numu + O16 (neutron) spline agrees with the
  30 knots computed locally with that release. The ratio local/official is
  0.992-1.015 (mean 0.9998) for E >= 0.3 GeV; it is 0.75-1.03 near threshold
  (0.13-0.28 GeV), where the cross section rises steeply and the local value is a
  500-nucleon Monte Carlo average.
- `gevgen` with these splines, tune AR23_20i_00_000, the TDR FD FHC `numu_flux`
  (`,NOWIDTH`, 0-120 GeV) and target Ar40 generated 1000 events. It
  computed no splines on the fly: the log has 0 "Creating cross section spline"
  lines, and `GMCJDriver` only summed the loaded splines. Event types: 747 CC,
  253 NC; 185 QE, 60 MEC, 332 RES, 416 DIS, 7 COH. All 1000 events are
  accepted, with error flag 0 and weight 1.

The gevgen log has 30 ERROR lines. None of them comes from spline loading, and
none removes or reweights an event:

| Count | Emitted by | When | Effect |
|---|---|---|---|
| 1 | `QELInteractionListGenerator::CreateInteractionListStrangeCC` | initialisation, numu + Ar40 | The ΔS=1 QE channel exists only for antineutrinos, so the list is empty for numu. No effect. |
| 23 | `KineGeneratorWithCache::AssertXSecLimits`, called from `QELEventGenerator` | one CC QE event, E = 27.4 GeV | Trial kinematics at Q2 ≈ 25-38 GeV2 give a negative dσ. The accept/reject test `xsec_max * rndm < xsec` rejects them. The event is then generated at Q2 = 3.3 GeV2 and kept. |
| 5 | `PDGLibrary::Find`, called from `HAIntranuke2018` (the AR23 FSI model) | 5 RES events (2 CC, 3 NC), E = 1.5-3.4 GeV | The residual nucleus after FSI knock-out (8H, 11He, 14Li, 26N, 29O) is not in the PDG table. Its mass is only printed in an INFO message; the remnant stays a `HadrBlob`. The events are kept. |
| 1 | `utils::kinematics::CohQ2Lim` | one NC COH event, E = 3.38 GeV | The computed Q2min is slightly negative and is clamped to 0, as the message says. The event is kept. |

The spline files are not committed.

### Fallback: computing splines locally

`scripts/dune/xsec.sh` (Ar40, AR23_20i_00_000, Default list; defaults: flavours
12,-12,14,-14,16,-16, EMAX 120 GeV, 500 knots) is kept only as a fallback:

```bash
scripts/dune/xsec.sh -p 14 -e 120 -n 500 -o <dir>/ar23_ar40_14.xml   # one flavour
scripts/dune/xsec.sh merge -o <dir>/ar23_ar40.xml <dir>/ar23_ar40_12.xml,<dir>/ar23_ar40_-12.xml,...
```

It is not usable as it stands for AR23 on argon. The `NievesQELCCPXSec` (CCQE)
knot just above threshold (E = 0.133 GeV) is orders of magnitude slower for
AR23 x Ar40 than for AR23 x O16 or G18_10b x Ar40 and did not finish in our
tests; away from threshold, one Ar40 CCQE spline with 500 knots up to 120 GeV
is already a long computation.

## Expected rates (`gen/dune/rates.tsv`)

`gen/dune/rates.tsv` lists, for each far-detector GENIE sample, the expected
number of interactions before oscillation, efficiency and smearing, and the
number of events to generate. It is written by `scripts/dune/rates.sh`
(`src/dune/ExpectedRates.C`).

### Exposure

| constant | value | source |
|---|---|---|
| `NUTIME`, `NUBARTIME` | 6.5 yr each | `tdr2017/globes_config/definitions.inc:3-4` |
| `LAMASS` | 40 kt | `tdr2017/globes_config/definitions.inc:5` |
| `@power` | 11.0 (1e20 POT/yr at 1.2 MW) | `tdr2017/globes_config/flux/Beam.inc:20,27` |
| POT | 6.5 x 1.1e21 = 7.15e21 per beam mode | |
| N_Ar | 40e9 g x 6.02214076e23 / 39.9623831 g/mol = 6.027809e32 | |
| exposure | 40 kt x 1.2 MW x 13 yr = 624 kt-MW-yr | |

### Samples

8 per beam mode; the RHC rows are the same with `_rhc`, the RHC flux file
`flux_dune_antineutrino_FD_uniform.root` and its histograms. `probe` is the
flavour given to `gevgen -p`; the flux histogram is that of the parent flavour.

| sample (FHC) | flux histogram (parent) | probe pdg | generator list |
|---|---|---|---|
| `numu_x_numu_fhc` | `numu_flux` | 14 | Default |
| `numubar_x_numubar_fhc` | `numubar_flux` | -14 | Default |
| `nue_x_nue_fhc` | `nue_flux` | 12 | Default |
| `nuebar_x_nuebar_fhc` | `nuebar_flux` | -12 | Default |
| `numu_x_nue_fhc` | `numu_flux` | 12 | CC |
| `numubar_x_nuebar_fhc` | `numubar_flux` | -12 | CC |
| `numu_x_nutau_fhc` | `numu_flux` | 16 | CC |
| `numubar_x_nutaubar_fhc` | `numubar_flux` | -16 | CC |

The appearance and nu_tau samples use the `CC` list because `src/FakeRecon.C`
gives NC events in those samples weight 0: the intrinsic sample on the same
flux already carries the full NC rate. In GENIE 3 the AR23 `Default` list
(`config/AR23_20i/TuneGeneratorList.xml`) has eleven generators whose processes
are weak CC: the nine of the `CC` list (`config/EventGeneratorListAssembler.xml`:
QEL-CC, RES-CC, DIS-CC, COH-CC-PION, DIS-CC-CHARM, QEL-CC-CHARM, MEC-CC, DFR-CC,
QEL-CC-LAMBDA) plus IMD and IMD-ANH, which scatter on atomic electrons.
`NuEInteractionListGenerator` (`src/Physics/NuElectron/EventGen/`) builds IMD
only for a numu probe and IMD-ANH only for a nuebar probe, so among the
CC-list samples only `numubar_x_nuebar_{fhc,rhc}` lose a process (IMD-ANH);
`numu_x_nue_*` and the four nu_tau samples lose nothing. The size is given
under "Rates" (at most 1.4e-4 of N_cc).

### Rates

With E_i the bin centres and Phi_i the contents (nu/m^2/POT) of the parent
histogram in the `_uniform.root` file, and `tot_cc`, `tot_nc` the Ar40 total
cross sections of the probe flavour from `gspl2root` (1e-38 cm^2 per nucleus,
tune AR23_20i_00_000, official spline package, 1000 log-spaced points over
0.01-120 GeV, linear interpolation):

    N_cc = POT x N_Ar x sum_i Phi_i x 1e-4 x tot_cc(E_i) x 1e-38
    N_nc = the same with tot_nc   (Default samples only; 0 for CC samples)
    N    = N_cc + N_nc

`tot_cc + tot_nc` leaves out nu-e elastic scattering of nue and nuebar (GENIE
labels it weak-mix, graph `ve_ccncmix`); it is 4-6e-4 of N in those samples.
The electron-target processes inside the totals are small: IMD (`imd_cc`,
numu probe only) and IMD-ANH (`imdanh_cc`, nuebar probe only) are at most
1.4e-4 of N_cc, and nu-e elastic NC (`ve_nc`, numu/numubar/nutau/nutaubar
probes) at most 3.6e-3 of N. All three are in the Default list and none in the
CC list: the CC-list samples lose IMD-ANH for a nuebar probe (see "Samples")
and nu-e elastic NC, which they are not meant to contain.

Events to generate:

    nevents = max(100000, 20 x N rounded up to the next multiple of 10000)

With at least 20 generated events per expected interaction before oscillation,
each MC event weighs at most 1/20 of a data event for any oscillation
parameters, so the MC variance in any bin is at most 5 % of the data Poisson
variance. The script stops if any `nevents` exceeds 2,000,000.

Results (AR23 on Ar40, 624 kt-MW-yr; `gen/dune/rates.tsv`): FHC numu CC
6.16e4, NC 2.13e4; RHC numubar CC 1.89e4, NC 8.45e3; the largest sample is
`numu_x_numu_fhc` with 1,660,000 events, and the 16 samples sum to 5,390,000
events. The cross-check against the GENIE 2.12 tables shipped with the TDR
configuration (`tdr2017_response.root`, `xsec/CC/<flavour>`, sigma/E per
nucleon x E x 40, nearest point outside 0.105-93.5 GeV) gives AR23 / 2.12 =
1.01-1.04 for the antineutrino and 1.12-1.13 for the neutrino intrinsic
samples (required 0.7-1.3).

### Running

    scripts/dune/rates.sh -x $xsec_file -d <outdir> [-s all|xsec|rates]

It needs `gspl2root` and `root` on `PATH` and `GENIE` set (see "Requirements"). The
`xsec` stage runs `gspl2root -f <xml> -p <pdg> -t 1000180400 --tune AR23_20i_00_000
-e 0.01,120 -l` for the six flavours into `<outdir>/xsec_<flavour>.root` (log `.log`),
and again with `--event-generator-list CC` for the probes of the CC-list samples;
then it checks that numu `tot_cc`(10 GeV) / 10 / 40 lies in 0.6-0.8
(1e-38 cm^2/GeV/nucleon; found 0.739). The `rates` stage repeats the unit
check and runs the macro, which writes `gen/dune/rates.tsv` and prints the
cross-check. Every output must be new: the script refuses to overwrite the
xsec files (`gspl2root` would open them in UPDATE mode), `rates.tsv` and
`<outdir>/rates.log`. The header of `rates.tsv` records POT, N_Ar, exposure,
the spline file name and sha256, the tune, the git commit and the nevents rule.
Each `gspl2root` log for a neutrino (not antineutrino) flavour has 2 benign
`CreateInteractionListStrangeCC` ERROR lines (see "Splines").

## Generation (`gen/dune/samples.txt`, `scripts/dune/gen.sh`, `scripts/dune/flat.sh`)

### Manifest

`gen/dune/samples.txt` has one row per far-detector sample, 16 rows (the 8
samples of "Samples" for FHC and for RHC), with the fields separated by `|`:

| column | content |
|---|---|
| `name` | sample name, the `sample` column of `gen/dune/rates.tsv` |
| `stem` | output stem under `$data_dir`: `<parent>/<parent>_x_<probe>_<FHC\|RHC>` |
| `pdg` | probe PDG code given to `gevgen -p` |
| `flux` | flux file relative to the repository: `flux_dune_{neutrino,antineutrino}_FD_uniform.root` |
| `hist` | flux histogram of the parent flavour |
| `nevents` | events to generate, the `nevents` column of `rates.tsv` |
| `run` | gevgen run number, 930000 + row index |
| `seed` | gevgen seed, 500000 + row index |
| `pot` | 7.15e21, the POT per beam mode (`rates.tsv` header) |
| `flux_pdg` | flavour of the flux (parent) |
| `list` | `gevgen --event-generator-list`: `Default` or `CC` |

The intrinsic samples (`numu_x_numu`, `numubar_x_numubar`, `nue_x_nue`,
`nuebar_x_nuebar`) use the `Default` list, the appearance and nu_tau samples
(`numu_x_nue`, `numubar_x_nuebar`, `numu_x_nutau`, `numubar_x_nutaubar`) the
`CC` list; the reason, and what the `CC` list leaves out, is given under
"Samples".

### Scripts

`scripts/dune/gen.sh [<sample> [nevents]]` runs, per manifest row,

    gevgen -r <run> -n <nevents> -e 0,120 -p <pdg> -t 1000180400
           -f <flux>,<hist>,NOWIDTH -F 0,0,1,0,0,0,0 --seed <seed>
           --cross-sections $xsec_file --tune AR23_20i_00_000
           --event-generator-list <list> --message-thresholds gen/genie/Messenger_production.xml

in `$data_dir/genie/<name>/`, writing `<name>.ghep.root`, the gevgen log
`<name>.gevgen.log` and gevgen's `input-flux.root`, and prints the sha256 of
`$xsec_file` (the official spline file, see "Splines"). It then checks that
`gtree` has exactly `nevents` entries and that the log has no "Creating cross
section spline" line (which would mean a spline was computed on the fly).
`<sample>` is a manifest name or 0-based row index; the optional event count
overrides the manifest (pilot runs).

`scripts/dune/flat.sh [<sample>]` runs only `PrepareGENIE -i <ghep>
-f input-flux.root,spectrum -t "1000180400[1]" -o <name>.prepared.ghep.root`
and `nuisflat -i GENIE:<prepared> -f GenericVectors -o
$data_dir/<stem>_flattree.root`, then checks that `FlatTree_VARS` has as many
entries as `gtree`. The entry counts are read with `root -q`, whose exit
status is the value of the last expression and is therefore ignored; the
printed values decide.

Both scripts need `working_dir` (the repository), `data_dir` and, for
`gen.sh`, `xsec_file`, and refuse to overwrite any output.

### Environment

`gen.sh` needs `gevgen` and `root` on `PATH` (GENIE 3 with the AR23 tune).
`flat.sh` needs `PrepareGENIE` and `nuisflat` from a NUISANCE build with GENIE
support, in the same GENIE and ROOT environment that generated the events. A
NUISANCE build without GENIE support has no `PrepareGENIE`. `PrepareGENIE`
prints 3 `AlgConfigPool` ERROR lines per run that do not affect the output.

### Normalisation

Each event of a DUNE sample stands for `N / nevents` interactions at
624 kt-MW-yr before oscillation, efficiency and smearing, with `N` the
expected interactions of the sample in `gen/dune/rates.tsv` (same official
splines, same flux) and `nevents` the number of generated events. This holds
because `gevgen` draws events in proportion to flux x cross section and every
event has weight 1. The DUNE fake-reconstruction step, which is not part of the
generation, applies this weight.

The `fScaleFactor` branch of the DUNE flat trees is not used. PrepareGENIE
rebuilds the cross section from the events, as a sum over interaction modes
of the per-mode, per-flux-bin average of the selected-process cross section,
and the result depends on the number of events per bin (empty mode-bin cells
count 0): on the 10000-event pilots it was 14-15 % below the spline
flux-averaged cross section.
`src/FakeRecon.C` is HK-specific and is not run on these files.

### Running

    export working_dir=<repository> data_dir=<output dir>
    export xsec_file=<dir>/genie_xsec/v3_06_00/NULL/AR2320i00000-k250-e1000/data/gxspl-NUsmall.xml
    scripts/init_data_dir.sh
    scripts/dune/gen.sh <sample>
    scripts/dune/flat.sh <sample>

One sample per call; the 16 samples are independent and can run as parallel jobs.

### Selecting the GENIE tune

The production tune is AR23_20i_00_000. Two optional environment variables
select another tune; when they are unset nothing changes:

| variable | read by | default |
|---|---|---|
| `genie_tune` | `scripts/dune/rates.sh` (gspl2root, recorded in the table header), `scripts/dune/gen.sh` (gevgen `--tune`) | `AR23_20i_00_000` |
| `rates_file` | `scripts/dune/rates.sh` (output table), `scripts/dune/recon.sh` (N per sample) | `gen/dune/rates.tsv` |

`xsec_file` must then hold splines of that tune. Example, the GENIE v2.12-like
`G00_00b_00_000` ("Default+MEC" historic tune in `config/G00_00b`):

    genie_tune=G00_00b_00_000 rates_file=gen/dune/rates_g00b.tsv \
      scripts/dune/rates.sh -x <g00b_ar40.xml> -d <dir>
    genie_tune=G00_00b_00_000 xsec_file=<g00b_ar40.xml> scripts/dune/gen.sh <sample>
    rates_file=gen/dune/rates_g00b.tsv scripts/dune/recon.sh <sample>

With a non-default `rates_file`, `recon.sh` takes N from that table and the
generated event count from the manifest (only probe and list must agree), so
the manifest `nevents` serve every tune; the table, its sha256 and its tune go
into the provenance string. The CC-list samples use the `CC` list of
`config/EventGeneratorListAssembler.xml`, which contains QEL-CC-LAMBDA. The
G00_00b `Default` list does not, so a G00_00b spline file for antineutrino
probes also needs the `LambdaCCQE` splines (otherwise gevgen computes them on
the fly and `gen.sh` stops). For the same reason `rates.sh` runs gspl2root a second time
with `--event-generator-list CC` for the probes of the CC-list samples, and
`ExpectedRates.C` adds that file's QEL-CC-LAMBDA graphs to `tot_cc` of the
CC-list samples when the Default list has none (G00_00b; for AR23 nothing is
added). The table header records the CC-list processes and where Λ was added. `dry_run=1 scripts/dune/gen.sh <sample>` prints
the gevgen command without running it.

### Pilot results

10000 events each of `numu_x_numu_fhc` and `numu_x_nutau_fhc`:

- gevgen exit 0, `gtree` and `FlatTree_VARS` 10000 entries, no spline computed
  on the fly; the gevgen ERROR lines are of the kinds seen with the splines
  (negative differential cross section trials, `PDGLibrary::Find`,
  `CohQ2Lim`, `StrangeCC`) plus, in the nu_tau sample, one MEC event whose
  outgoing nucleon pair had no open decay channel; GENIE flags such events
  unphysical and regenerates them at the same energy, nothing is dropped or
  reweighted.
- `PDGnu` is the probe flavour in every event; the nu_tau CC sample has no NC
  event; the numu Default sample has an NC fraction of 0.2513 against
  N_nc / N = 0.2567 from `rates.tsv` (z = -1.2).
- Mean `Enu_true` 5.73 GeV (numu) and 20.26 GeV (nu_tau) against the
  flux x cross section expectation 5.80 and 20.29 GeV.
- The `Enu_true` spectrum against flux x cross section in 0.5 GeV bins (merged
  from the high-energy end to at least 20 expected events per bin): chi2/ndf
  51.7/61, p = 0.80 (numu) and 93.2/108, p = 0.84 (nu_tau); largest pull 2.7.
- Size per event: GHEP 1.0-1.2 kB, prepared GHEP 1.06-1.2 kB, flat tree
  0.42-0.44 kB.

## Fake reconstruction (`src/dune/FoldResponse.C`, `scripts/dune/recon.sh`)

`scripts/dune/recon.sh` turns each flat tree into a fakerecon tree,
`$data_dir/<stem>_fakerecon.root`, next to `<stem>_flattree.root`. It is the DUNE
counterpart of `scripts/recon.sh` + `src/FakeRecon.C`, which are HK-specific and
are not used here. No oscillation weight is computed and no selection file is
written.

### Method

GLoBES computes, per channel, `rate(reco bin i) = eff[i] x sum_k R[i,k] x
(flux x xsec)(true bin k)`. The folding does the same event by event:

- Every event stands for `N / nevents` interactions (`POTWeight`, see
  "Normalisation").
- For each channel the event belongs to, the macro takes the true-energy bin `k`
  of `Enu_true` on the x axis of `smearing/<energy_name>`.
- It draws the reconstructed bin `i` from column `k`, with probabilities
  `R[i,k] / sum_i R[i,k]`.
- It draws `Enu_rec` uniformly inside bin `i`, stored as a float with
  `lo <= Enu_rec < hi`.
- It sets `SelEffWeight = efficiency/<FHC|RHC>/<channel>` in bin `i`.

The random seed is the manifest `seed`, so the same input gives the same output.

### Channel lookup

The lookup is driven by `tdr2017/channels.tsv`. An event matches a channel when
all of the following hold:

- the beam mode equals the sample's;
- the polarity equals the sign of the flux flavour;
- the initial flavour equals the flux flavour;
- either the event is CC, the channel's `xsec_name` is CC and its final flavour is
  the event's neutrino flavour (`e`/`m`/`t`), or the event is NC and the channel is
  NC with final flavour `NOSC_m`.

As a result:

- Every numu/numubar-flux event matches two channels, one in an appearance rule
  and one in a disappearance rule. This holds for CC events of any flavour and for
  NC events.
- A nue/nuebar CC event matches one channel.
- NC events of the nue/nuebar samples match none, because the GLoBES NC channels
  are defined on the numu/numubar flux only.

There is one output row per (event, matched channel). The two selections of an
event are treated as independent, as in GLoBES.

### Branches

The tree `FlatTree_VARS` keeps every flat-tree branch, as the HK fakerecon does,
and adds:

| branch | meaning |
|---|---|
| `Enu_rec` (F) | reconstructed energy [GeV] |
| `POTWeight` (D) | `N / nevents`: interactions per event at 624 kt-MW-yr, before oscillation |
| `SelEffWeight` (D) | post-smearing efficiency in the drawn bin |
| `SampleIndex` (I) | GLoBES rule of the channel: 0 `nue_app`, 1 `numu_dis`, 2 `nuebar_app`, 3 `numubar_dis` |
| `ChannelIndex` (I) | 0-based data row of `channels.tsv` |
| `flux_pdg` (I) | flux (parent) flavour |
| `isRHC` (O) | beam mode |
| `flat_entry` (L) | entry in the flat tree, equal to the GHEP entry |
| `true_bin`, `reco_bin` (I) | 0-based bins `k` and `i` |

- **Alignment with GHEP entries.** Use `flat_entry`. `src/genie/genie_splines.cxx`
  assumes one row per event and HK's drop rules, so it does not apply to these files
  as it is. No HK drop rule is applied here: with `N / nevents` every generated event
  must stay.
- **Not used.** `fScaleFactor` is carried over from the flat tree and must not be
  used. There is no `OscWeight`.
- **Metadata.** `TNamed` objects record `sample`, `beam`, `flux_pdg`, `channels`,
  `rules`, `N`, `nevents`, `POTWeight`, `seed`, `input` (file name of the flat tree)
  and `provenance`. The provenance holds the git commit and the sha256 of the macro,
  the script, the response file, `channels.tsv`, `rules.tsv`, the rates table and
  the input flat tree.
- **Excluding nu_tau.** The nu_tau channels are ChannelIndex 6, 7, 16, 17, 22, 23,
  28 and 29. Excluding these rows is the switch for comparison with the GLoBES
  configuration (see "nu_tau CC backgrounds").

### What is not written

- **Empty column.** No row is written when column `k` of the channel's matrix sums
  to 0 ("Known response limitations"). This affects:
  - nuebar at 0-0.5, 0.875-1 and 2.125-2.25 GeV;
  - nu_tau (nu_tau-bar) below 2.625 (3.375) GeV;
  - numu/numubar at 0-0.125 GeV.
- **Out of range.** No row is written when `Enu_true` is outside 0-110 GeV.

The script prints both counts per channel. In the AR23 production the empty
columns remove at most 1.5 % of a channel's events (`numubar_x_nutaubar_rhc`), and
no event is out of range.

### Running

    export working_dir=<repository> data_dir=<output dir>
    scripts/dune/recon.sh [sample]      # by name or 0-based manifest row; all if omitted

It needs `root` on `PATH`. The script reads the manifest row (stem, `flux_pdg`,
`seed`, `nevents`) and the `rates.tsv` row (beam, `N`, `nevents`), and checks that
they agree. It refuses to overwrite an output and prints, per sample:

- events read and the number of channels per event;
- rows written per channel;
- rows not written and why.

The 16 production samples give 8,287,467 fakerecon rows.

### Closure test

The test ran on all 16 samples, 32 (sample, channel) pairs.

- **Row consistency.** Every row agrees with its flat-tree entry and with the
  response: channel, bins, `SelEffWeight`, `POTWeight`, `SampleIndex`, and
  `Enu_rec` inside `reco_bin`. The row count of each channel equals the matched
  events with a non-empty column.
- **Drawing.** The per-bin sum of `POTWeight x SelEffWeight` agrees with
  `eff[i] x sum_k R[i,k] n_k`, with `n_k` taken from the events. All 32 have
  p > 0.001; the smallest is 0.030, which over 32 tests is P = 0.62.
- **Absolute rate.** The selected total agrees with the same folding of
  POT x N_Ar x flux x spline cross section. MC/prediction is 0.990-1.020, all within
  max(3 sigma, 2 %).

### Open points

- An event with an appearance and a disappearance channel is in two rows.
- How GLoBES places a sampling point inside its true-energy interval is not
  established (see "Open items" above). Here the true bin is the interval that
  contains `Enu_true`.
- True energies with an empty matrix column are lost.
- The migration matrices and efficiencies come from the TDR simulation with GENIE
  2.12, not AR23.

## Selection files (`src/dune/SelectFD.C`, `scripts/dune/select.sh`)

`scripts/dune/select.sh` writes what GUNDAM reads. It is the DUNE counterpart of
`scripts/select.sh` + `src/FakeSelect.C`, which are HK-specific (ring samples) and are
not used here.

**Inputs.** For each beam mode, the `$data_dir/<stem>_fakerecon.root` files of the
manifest rows (`gen/dune/samples.txt`) whose name ends in `_fhc` / `_rhc`, in manifest
order (8 per beam mode), plus `tdr2017/channels.tsv` and `tdr2017/rules.tsv`.

**Outputs.**

| file | content | written by |
|---|---|---|
| `$data_dir/fakeselect_FHC.root`, `$data_dir/fakeselect_RHC.root` | one tree `FakeSelect` (the HK tree name) per beam mode | `src/dune/SelectFD.C` |
| `$data_dir/parameters/oscProb/grid_DUNE.root` | histogram `energyBinning`, the true-energy grid of the tabulated oscillation dials: `src/MakeOscGrid.C(<file>, 12000, 0.0, 120.0)`, 0.01 GeV bins from 0 to 120 GeV (the flux reaches 118 GeV) | `src/MakeOscGrid.C` (shared with HK) |

**What `SelectFD.C` does.** The GLoBES selection is already in the fakerecon rows (one
row per event and matched channel, `SelEffWeight` = post-smearing efficiency, see "Fake
reconstruction"). `SelectFD.C` copies every row of the fakerecon files of one beam mode
into `FakeSelect`:

- no row is dropped, no random number is drawn, no oscillation weight is written;
- it checks every row: `isRHC` must match the beam mode, `ChannelIndex` must be a
  channel of that beam mode, and `SampleIndex` must be the rule of that channel;
  otherwise it stops;
- it sets `FileIndex` to the manifest row of the input file and `EventType` to
  `SampleIndex`.

**`SampleIndex`** is the GLoBES rule of the row's channel (`rules.tsv`), as already
written by `FoldResponse.C`:

| SampleIndex = EventType | rule | beam |
|---|---|---|
| 0 | `nue_app` | FHC |
| 1 | `numu_dis` | FHC |
| 2 | `nuebar_app` | RHC |
| 3 | `numubar_dis` | RHC |

In the HK selection files `SampleIndex` is the input-file index; here that is
**`FileIndex`**, the 0-based manifest row (0-15) of the source sample.

The weight of a row before oscillation is `POTWeight x SelEffWeight`, in events at
624 kt-MW-yr. GUNDAM applies the oscillation probability by a dial on `Enu_true`.

### Branches

| branch | meaning |
|---|---|
| `SampleIndex` (I) | the rule, as above |
| `EventType` (I) | the analysis sample, as HK `EventType` (HK selects samples with `EventType == k`); here equal to `SampleIndex`; the HK value -2 (not selected) does not occur |
| `FileIndex` (I) | manifest row (0-15) of the source sample |
| `isRHC` (O), `flux_pdg` (I), `PDGnu` (I), `cc` (B), `Enu_true` (F) | as in the fakerecon tree |
| `Enu_rec` (F), `POTWeight` (D), `SelEffWeight` (D) | as in the fakerecon tree |
| `ChannelIndex` (I), `reco_bin` (I), `true_bin` (I), `flat_entry` (L) | as in the fakerecon tree; `flat_entry` aligns rows with GHEP entries |

`TNamed` objects record `beam`, `channels` (ChannelIndex, channel, rule, SampleIndex),
`rules`, `manifest_rows` (FileIndex, rows, input file name), `weights` and `provenance`.
The provenance holds the git commit and the sha256 of the macro, the script,
`channels.tsv`, `rules.tsv` and every input file.

### Choices

- **nu_tau CC backgrounds** (`abs(PDGnu) == 16`, ChannelIndex 6, 7, 16, 17, 22, 23, 28,
  29) are kept and are on by default. The TDR analysis (arXiv:2006.16043) includes them;
  the GLoBES release does not, because its nu_tau cross sections are zero (see "nu_tau CC
  backgrounds"). To compare with the GLoBES configuration, switch them off downstream
  with a weight condition on `PDGnu`. Nothing is dropped here.
- **Oscillation baseline and density** (used by the GUNDAM dials, not by these files):
  1284.9 km and 2.848 g/cm^3, from `$lengthtab` and `$densitytab` in
  `tdr2017/globes_config/DUNE_GLoBES.glb:11-12` (arXiv:2006.16043 quotes 1285 km). The
  GLoBES `@norm` corresponds to 1300 km, so the GLoBES configuration's own rates are
  1.0236 times the physical rate computed from the same inputs.

### Running

    export working_dir=<repository> data_dir=<directory with the *_fakerecon.root files>
    scripts/dune/select.sh

The script needs `root` on `PATH` and `$data_dir/parameters/oscProb/`
(`scripts/init_data_dir.sh`). It refuses to overwrite any of the three outputs and
treats exit status 1 of `root -q` as success, as `scripts/genie/make_covariances.sh`
does.

### Results (AR23 production)

| file | rows |
|---|---|
| `fakeselect_FHC.root` | 5,425,670 |
| `fakeselect_RHC.root` | 2,861,797 |

Together these are the 8,287,467 fakerecon rows. Checks:

- **Nothing lost.** Rows and `sum POTWeight x SelEffWeight` per channel equal the
  fakerecon files exactly.
- **Oscillated rates.** With the oscillation applied per event (NO, delta_CP = 0,
  arXiv:2103.04797 TABLE II), the per-channel and per-rule totals in 0.5-8 GeV equal the
  sum of `POTWeight x SelEffWeight x P(Enu_true)` over the fakerecon rows exactly, with
  and without nu_tau.
- **Grid.** Taking the probability at the centre of the event's `grid_DUNE.root` bin
  changes the rule totals by at most 2.1e-5 and any 0.125 GeV reconstructed bin in
  0.5-8 GeV by at most 6.4e-4.

### Not yet in these files

- **Cross-section dials.** The GENIE Reweight response graphs for AR23 are not
  included.
- **Two rows per event.** An event with both an appearance and a disappearance channel
  is in two rows, one in each rule, as in GLoBES.

## Oscillation covariances (`src/dune/MakeOscCov.C`, `scripts/dune/make_covariances.sh`)

`scripts/dune/make_covariances.sh` runs `src/dune/MakeOscCov.C` and writes
`$data_dir/parameters/oscProb/oscCovDUNE.root`. It needs `root` on `PATH` and
`$data_dir/parameters/oscProb/` (`scripts/init_data_dir.sh`), and refuses to overwrite
the output. The file contains

- `osc_param_names` (TObjArray of TObjString, the 7 parameter names),
- `osc_param_priors` (TVectorD, the prior values),
- `osc_param_cov` (TMatrixD, diagonal, sigma^2),

the layout of `oscCovHK.root` (`MakeOscCov` in `src/MakeCovariances.C`). The oscillation
grid `grid_DUNE.root` next to it is written by `scripts/dune/select.sh`.

All values are from arXiv:2006.16043v2, Table 8 (p. 21), normal ordering. The relative
uncertainty there is 1/6 of the 3 sigma range.

| parameter | prior | sigma | from |
|---|---|---|---|
| PMNS_SIN_SQUARED_12 | 0.309815004 | 0.0125563842 | theta12 = 0.5903 rad, 2.3 % |
| PMNS_SIN_SQUARED_13 | 0.0223317554 | 0.000664920465 | theta13 = 0.150 rad, 1.5 % |
| PMNS_SIN_SQUARED_23 | 0.580253195 | 0.0350456577 | theta23 = 0.866 rad, 4.1 % |
| PMNS_DELTA_MASS_SQUARED_21 | 7.39e-5 eV^2 | 2.0692e-6 | 2.8 % |
| PMNS_DELTA_MASS_SQUARED_32 | 2.451e-3 eV^2 | 3.1863e-5 | 1.3 % |
| PMNS_DELTA_CP | 0 | pi (placeholder) | Tables 6/7, NO column; no uncertainty given; Flat prior in GUNDAM |
| PMNS_SIGN_MASS_SQUARED_32 | +1 | 0.1 | normal ordering; fixed in GUNDAM |

- **sin^2 parameters.** prior = sin^2(theta) and
  sigma(sin^2 theta) = sin(2 theta) x relative uncertainty x theta.
- **Same values as the GLoBES release.** These are also the values of arXiv:2103.04797v2
  TABLE II (p. 12), which its spectra (FIG. 4) use with delta_CP = 0.
- **Matter density.** 2.848 g/cm^3 (Table 8, 2 %) is not a parameter here. The GUNDAM dials
  use it fixed, with baseline 1284.9 km (`DUNE_GLoBES.glb:11-12`; arXiv:2006.16043 quotes
  1285 km) and electron fraction 0.5.

**Where GUNDAM reads them.** The GUNDAM configuration is `config_dune.yaml` in the
`gundam_lbl_config` repository, branch `dune-fd`. Its parameter set
`inputs/dune/parameters/configParSet.yaml` reads this file as
`parameterDefinitionFilePath: "${data_dir}/parameters/oscProb/oscCovDUNE.root"` and the
grid as `BINNING_FILE ${data_dir}/parameters/oscProb/grid_DUNE.root`. The prior values
and prior types (Gaussian or Flat) written in that YAML file take precedence over the
values in the ROOT file; the sigmas of the Gaussian parameters come from `osc_param_cov`.

**Check of the prefit spectra:**

- With NuOscillator tabulated on `grid_DUNE.root`, GUNDAM reproduces the
  oscillated rates of the selection files (NuFast per event, NO, delta_CP = 0). The
  per-sample totals agree within 2e-5 and single bins within 1.2e-3 (0.5-8 GeV).
- Against the TDR tables (arXiv:2006.16043 Tables 6 and 7, 336 kt-MW-yr, 0.5-10 GeV),
  every non-nu_tau class equals within 1 % the product of two known factors:
  - AR23 / GENIE 2.12;
  - the GLoBES release against the TDR analysis (with the release's `@norm` factor
    1.0236 removed).
