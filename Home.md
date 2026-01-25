# Installation


## Install on local machine


### Install scripts

Using Conda:
* `conda create -n dcmr python=3.10`
* `conda activate dcmr`
* `git clone git@github.com:cmr-sims/dcmr.git`
* `cd dcmr`
* `pip install -e .`
* `pip install jupyterlab`
* `pip install -m ipykernel install --user --name dcmr`

Using uv:
* Clone the code project
* In the terminal, in the main directory: `uv sync`
* `uv run ipython kernel install --user --env VIRTUAL_ENV "$(pwd)/.venv" --name=dcmr`

When using `uv`, the Python environment will be fully specified based on the `uv.lock` file. Script commands shown below may have `uv run` prepended to them to ensure they are run in the uv-managed environment. Alternatively, you can manually activate the virtual environment before running shell scripts; for example, on macOS and Linux, run `. .venv/bin/activate` to activate the environment (sourcing `.profile` will also activate the environment).

### Set paths to data and results

* `. .profile` - edit the `.profile` file to set the paths to results, figures, and model fits

### Launch Jupyter

* `jupyter lab &`


# Analysis


## Create distributed semantic model


### Extract Wikipedia text

Most articles are taken from an archive saved just before the experiment was run:
* Download Wikipedia dump archived on 2008-01-03 (data were collected between 2008-03-17 and 2009-08-07)
* `conda create -n wikiextractor python=3.7` (installation failed when using python 3.8, so using a different environment here)
* `conda activate wikiextractor`
* `pip install wikiextractor`
* `cd [output directory]`
* `wikiextractor -o text/2008-01-03/ dumps/enwiki-20080103-pages-articles.xml`

A few articles from the 2008 version didn't match the item well and were taken from the 2015-02-19 version instead:
* Download Wikipedia dump archived on 2015-02-19
* `wikiextractor -o text/2015-02-19/ dumps/enwiki-20150219-pages-articles.xml`


### Get text for each item

Install yet another environment to avoid dependency issues:
* `conda create -n cfr_use python=3.8`
* `conda activate cfr_use`
* `pip install wikivector`

Get text for the 2008 version:
* `cd [main output directory]`
* `wiki_header wikipedia/text/2008-01-03`
* `wiki_check_map wikipedia/text/2008-01-03/header.csv dcmr/cfr/wiki2use/item_map.csv`
* `export_articles wikipedia/text/2008-01-03/header.csv dcmr/cfr/wiki2use/item_map.csv dcmr/cfr/wiki2use/articles`
* `wiki_remove_tags dcmr/cfr/wiki2use/articles dcmr/cfr/wiki2use/articles_edited`

Get text for the 2015 version and copy just the improved articles:
* `wiki_header wikipedia/text/2015-02-19`
* `wiki_check_map wikipedia/text/2015-02-19/header.csv dcmr/cfr/wiki2use/cfr_2015/item_map.csv`
* `export_articles wikipedia/text/2015-02-19/header.csv dcmr/cfr/wiki2use/cfr_2015/item_map.csv dcmr/cfr/wiki2use/cfr_2015/articles`
* `cp dcmr/cfr/wiki2use/cfr_2015/articles/{BIG\ BEN,GATEWAY\ ARCH,WASHINGTON\ SQUARE\ ARCH,SUPREME\ COURT}.txt dcmr/cfr/wiki2use/articles_edited`


### Create model weight patterns

* `embed_articles dcmr/cfr/wiki2use/item_map.csv dcmr/cfr/wiki2use/articles_edited dcmr/cfr/wiki2use/vectors.hdf5`
* Run `create_patterns.ipynb` to generate `dcmr/cfr/cfr_patterns.hdf5`
* Run `plot_schematic.ipynb` to generate a schematic illustrating the different components of context
* Run `plot_sem.ipynb` to create plots illustrating the semantic similarity model and sample weight matrices


## Simulation analysis 1

Set up a Python virtual environment on the computer or cluster you are running on. Edit the `.profile` file to activate your Python environment and define STUDYDIR to point to the main simulation directory (with a subdirectory called `cfr`). The `$STUDYDIR/cfr` directory must contain a `cfr_data.csv` file with free-recall data and a `cfr_patterns.hdf5` file with network weights for the model for each item. Fit results will be saved in `$STUDYDIR/cfr/fits/$fit/$model`, where `$fit` is specified when running the scripts and `$model` is constructed based on the model specification.

### Fit model variants

* `dcmr-plan-compose-switchboard --intercept --free-t --no-free-b --semantics context cfr fits fea -- '-n 5 -r 50 -j $jobs -t 0.00001`
  * Set the `-j $jobs` flag to run using parallel threads. For example, `-j 4` indicates that 4 cores should be used to run the search
* Because researchers have different computational resources available for running code, this just prints out the commands you need to run (one line per command), but does not run them. Commands on different lines may be run in parallel. This allows for flexibility in how you want to execute the code. 
  * If running parameter searches for different models in parallel, each command could be run on a different compute node of a cluster.
  * To run parameter searches for different models in serial, direct the command output to a file (e.g., `dcmr-plan 1 fit > sim1_fit.sh`) then run it using Bash (e.g., `bash sim1_fit.sh`). Running in serial will take a long time.
* Regardless of whether parameter searches for different models are run in parallel or in serial, setting the `$jobs` input makes it possible to use multiple parallel threads on a computer to run parameter searches for multiple subjects and search replications in parallel.

Old commands running one step at a time:
* `dcmr-plan 1 fit $jobs` to print commands to run the fit for simulation analysis 1 with `$jobs` parallel threads. If `$jobs` is omitted, subjects will be fit in serial.
* Run cross-validation for model comparison purposes
  * `dcmr-plan 1 xval $jobs`
* Make HTML reports for the fits
  * `dcmr-plan 1 plot`

### Analyze model results

* Plot fitted behavior
  * Run `sim1_model_fit.ipynb`
* Plot model comparison
  * Run `sim1_model_comp.ipynb`


## Simulation analysis 2

This analysis includes model variants where context updating rate (beta) can vary between sublayers of context, combinations of restricted beta parameters (i.e., non-integrative context sublayers), and the MP16 model where context only has item-unique units, but semantic item-item associations can influence recall.

### Fit model variants

* Fit model variants
  * `dcmr-plan 2 fit $jobs`
* Run cross-validation
  * `dcmr-plan 2 xval $jobs`
* Plot model fits
  * `dcmr-plan 2 plot`

### Analyze model results

* Plot fitted behavior
  * Run `sim2_model_fit.ipynb`
* Plot model comparison
  * Run `sim2_model_comp.ipynb`


## Simulation analysis 3

### Fit model variants

* Commands to run switchboard model fitting, cross-validation, and report generation
  * `dcmr-plan-compose-switchboard --intercept --free-t --free-b cfr switchboard sem-dis-sub -- '-n 5 -r 50 -j 24 -t 0.00001'`

### Run pattern classification

* Classification
  * Aperture-format pattern MAT-files were exported to a simpler pair of files, `sub-XXX_events.csv` and `sub-XXX_pattern.txt`. The CSV file can then be read into a Pandas DataFrame and the text file can be read into a numpy array. I don't know what script I used to do this. But it would have involved loading each pattern, using something like `get_dim(pat.dim, 'ev')` to get the events, converting to Psifr format, and writing them out. Saving the pattern would just involve accessing the pattern using something like `get_pattern(pat)` and writing using the Matlab save function.
  * EEG pattern classification cross-validation to get classifier evidence for each category on each trial:
    * `dcmr-decode-eeg dcmr/cfr/eeg/study_patterns/export dcmr/cfr/eeg/decode/logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`
  * Context pattern classification based on USE sublayer (including the same events included in the EEG data):
    * `dcmr-decode-context dcmr/cfr/cfr_data.csv dcmr/cfr/cfr_patterns.hdf5 dcmr/cfr/fits/v5/cmrs_fcf-loc-cat-use_sl-B_enc-B_rec_fix-B_rec_cat1-B_rec_use1 dcmr/cfr/eeg/decode/logreg_pmvpa_r10/ use logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`

### Analyze results

* Classification statistics
  * `sim3_class_context.ipynb`
  * `sim3_class_eeg.ipynb`
* Model comparison
  * `sim3_model_comp.ipynb`
* Fitted behavior
  * `sim3_model_fit.ipynb`
* Model visualization
  * `sim3_schematic.ipynb`

## Simulation analysis 4

### Fit model variants

* Commands to run switchboard model fitting, cross-validation, and report generation
  * `dcmr-plan-compose-switchboard --intercept --free-t --free-b cfr switchboard sem-dis-sub -- '-n 5 -r 50 -j 24 -t 0.00001'`

### Analyze results

* Classification statistics
  * `sim4_class.ipynb`
* Model comparison
  * `sim4_model_comp.ipynb`
* Fitted behavior
  * `sim4_model_fit.ipynb`


## Simulation analysis 5

### Fit model variants

* Embed PEERS stimuli as universal sentence encoder (USE) vectors
  * `dcmr_embed_peers.py dcmr/peers/peers_data.csv dcmr/peers/peers_patterns.hdf5 dcmr/peers/peers_use.npz`
* Print commands to run fits
  * `dcmr-plan 5 fit $jobs`
* Print commands to run cross-validation for model comparison
  * `dcmr-plan 5 xval $jobs`
* Plot fits
  * `dcmr-plan 5 plot`

### Analyze results

* Plot fitted behavior
  * Run `sim5_model_fit.ipynb`
* Plot model comparison
  * Run `sim5_model_comp.ipynb`
* Sample semantic similarity plots for schematic
  * `sim5_schematic.ipynb`
