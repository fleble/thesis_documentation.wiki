# Setup environment for the stat inference framework

Source the following file:
```bash
#!/bin/bash

current_dir=${PWD}
cmssw_dir=/work/cazzanig/CMSSW_10_2_13/src

mamba deactivate
source $VO_CMS_SW_DIR/cmsset_default.sh
cd $cmssw_dir
cmsenv
cd $current_dir
```
