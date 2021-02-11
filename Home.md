# Data structures

## Parcellations and R2 maps 

Folder:

`<type_experiment>/dataset-<type_data>_tasks-<task_name>_cluster-<n_cluster>_states-<n_state>_batches-<n_batch>_reps-<n_rep>_fwhm-<fwhm>` 

where:
 * `type_experiment` is the name of the experiment `['friends-s01', 'friends-s01_clean', 'friends-s01_clean_multi_fwhm', 'friends', 'hcptrt', 'movie10']`
 * `type_data` is the name of the cneuromod dataset `['friends', 'movie10', 'hcptrt']`
 * `task_name` is the name of the task, and depends on `type_experiment` 
   * for `friends-s01*` ['s01even', 's01odd']
   * for `friends` ['s01', 's02'] 
   * for `hcptrt` ['restingstate', 'gambling', 'motor', 'social', 'wm', 'emotion', 'language', 'relational']
   * for `movie10` ['bourne', 'wolf', 'life1', 'life2', 'figures1', 'figures2']
 * `n_cluster, n_states` are the number of clusters and states, respectively. The parameters depend on the type of experiment.
   * for `friends-s01` [20-60, 20-120, 50-150, 50-300, 300-900]
   * for other experiments [64-256, 64-512, 256-1024]
 * `n_batch` is the number of batches for dypac. Because dypac scales well enough for `cneuromod2020`, all experiments are run with `n_batch=1`.
 * `n_rep` number of cluster replication per run. Always set to `n_rep=100`.
 * `fwhm` is the smoothing parameter for fMRI data. Depends on the experiment:
   * for `friends-s01` and `friends-s01_clean`: `[5, 8]`.
   * for all other experiments `[5]`. 
 
