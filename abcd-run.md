As instructed in https://github.com/cesarecazzaniga/ABCD_Disco_framework

Some "hacks":
* Preparing the histograms (`--analyse_ABCD_Disco`) takes a lot of time because of all the variations for all signals. I ran things locally abusing the login nodes using `nohup`, e.g.:
```
nohup python makeABCD_Disco.py --config configs/sdt_allBkgs_disco_0p001_closure_0p06_damp_1_net_64_32_16_8_trainingAllYears_eval2018 --version 5 --analyse_ABCD_Disco > 2018_1SVJ.log 2>&1 &
```
and changing the config by hand for each category
* 