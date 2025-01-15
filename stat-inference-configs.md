# Configs

Base path = `/t3home/fleble/SVJ/StatInferenceFramework/configs/`

Example config for 1 category:
* without systematics: `mMedScan_rInv-0p3_mDark-20_yukawa-1_syst_mc_2018_2SVJ`
* with systematics: `mMedScan_rInv-0p3_mDark-20_yukawa-1_syst_mc_2018_2SVJ`

Example config for combination:
* without systematics: `mDarkScan_mMed-2000_rInv-0p3_yukawa-1_noSyst_data_run2_combination0_10PctUnc`

List of configs ran for the thesis:
`/t3home/fleble/SVJ/StatInferenceFramework/run_makeStatInference.sh`    
Names should be self explanatory, apart from:
* `combination` -> 1SVJ + 2SVJ + 3PSVJ
* `combination0` -> 0SVJ + 1SVJ + 2SVJ + 3PSVJ

Some settings (what to run), are defined globally in `/t3home/fleble/SVJ/StatInferenceFramework/central_settings.py`:
```python
#actions              
generate_pseudo_data = False
do_fits = False

#rMin = 0
#rMax = 2

# Example to run limits
prepare_histograms = 1
prepare_cards = 1
run_combine = 1
collect_limits = 1
plot_limits = 1
run_postfit_results = 0
run_impacts = 0
method = "AsymptoticLimits"

# Example to run fit diagnostics (after limits pass)
prepare_histograms = 0
prepare_cards = 0
run_combine = 1
collect_limits = 0
plot_limits = 0
run_postfit_results = 1
run_impacts = 0
method = "FitDiagnostics"

# Example to run impacts (after limits pass)
prepare_histograms = 0
prepare_cards = 0
run_combine = 0
collect_limits = 0
plot_limits = 0
run_postfit_results = 0
run_impacts = 1
method = "AsymptoticLimits"  # does not matter
```

To run impacts for Asimov data, need to set `run_blind = True` in the respective `statInference_processing.py` config file (with the latest version of the code from the repo).