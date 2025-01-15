# Unskimmed samples
Defined in https://github.com/fleble/SVJProcessing/blob/main/dataset_configs/t_channel_datasets_paths.py

# Skimmed samples
* At FNAL in `root://cmseos.fnal.gov//store/user/lpcdarkqcd/tchannel_UL/skims/<year>/<selection>/<variation>/<process>`
* At PSI T3 in:
  * `/pnfs/psi.ch/cms/trivcat/store/user/fleble/MLFW/tree_maker/dataset11/<year>/<selection>/<variation>/<process>` without WNAE score
  * `/pnfs/psi.ch/cms/trivcat/store/user/fleble/MLFW/tree_maker/dataset11_wnae/<year>/<selection>/<variation>/<process>` with WNAE score

E.g. `/pnfs/psi.ch/cms/trivcat/store/user/fleble/MLFW/tree_maker/dataset11_wnae/2018/t_channel_pre_selection/nominal/t-channel_mMed-2000_mDark-20_rinv-0p3_alpha-peak_yukawa-1`

Processes starting with `training_t-channel_` are the "old" samples:
* With wrong cross-section (about two times too small)
* Without info for systematic variations
* With higher stat
* Used for training the DNN
