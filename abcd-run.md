As instructed in https://github.com/cesarecazzaniga/ABCD_Disco_framework

Need to run each step one-by-one, sometimes changing the config in between:
* `--make_input_datasets`
* `--prepare_files`
* `--train_model --mdmm`
* `--evaluate_model`
* `--analyse_ABCD_Disco`
* `--apply_ABCD_Disco`


Some "hacks":
* To prepare the input files (`--make_input_datasets`), I run locally. If doing bkg + signal, some counter in uproot overflows. Need to do all bkgs, then all signals separately by commenting out the corresponding config. It is important to uncomment everything for the next steps!
* For the training (`--train_model --mdmm`), I hacked the code to have 32 batches per epoch. Can increase to 64 or 128. Too many batches per epoch otherwise!
* After the training, to have high stat for both training and test, I rename the training data into test data and vice versa. I also use the full grid of signal samples for the evaluation. See the differences between `/work/fleble/SVJ/abcd_disco/dataset11/training_set1/data_inclusive_2018` and `/work/fleble/SVJ/abcd_disco/dataset11/training_set1/data_inclusive_eval2018` (training_set2 has the pileup weights for signal, that's the difference compared to training_set1)
* Preparing the histograms (`--analyse_ABCD_Disco`) takes a lot of time because of all the variations for all signals. I ran things locally abusing the login nodes using `nohup`, e.g.:
```
nohup python makeABCD_Disco.py --config configs/sdt_allBkgs_disco_0p001_closure_0p06_damp_1_net_64_32_16_8_trainingAllYears_eval2018 --version 5 --analyse_ABCD_Disco > 2018_1SVJ.log 2>&1 &
```
and changing the config by hand for each category. It can take up to half a day for inclusive and 0SVJ samples!
