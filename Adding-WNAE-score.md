To quickly add the WNAE score to the skims, and have them quickly available in general, I copy the skims from FNAL to the PSI T3. This takes several hours (less if parallelizing by running in parallel several "copy jobs" and using nohup to not bother when logging out).

See this file `/t3home/fleble/SVJ/copy_files_from_FNAL/copy_files_from_fnal.sh` to copy skims from FNAL to the PSI T3.

Then see [MLFramework/run_write_losses_wnae_thesis.sh](https://github.com/eth-svj/SVJanalysis/blob/main/MLFramework/run_write_losses_wnae_thesis.sh) to make the WNAE inference. This bash script sends jobs, one per skim, adding all the WNAE scores (picking the epoch and version as specified in the bash script, and making use of the config files specified). 
