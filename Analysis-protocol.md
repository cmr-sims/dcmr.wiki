# Installation


## Install on local machine


### Install scripts

* `conda create -n dcmr python=3.10`
* `conda activate dcmr`
* `git clone git@github.com:cmr-sims/dcmr.git`
* `cd dcmr`
* `pip install -e .`
* `pip install jupyterlab`
* `pip install -m ipykernel install --user --name dcmr`


### Launch Jupyter

* `. .profile` - edit this to set the paths to results, figures, and model fits
* `jupyter lab &`


# Analysis


## Create distributed semantic model


### Extract Wikipedia text

Most articles are taken from an archive saved just before the experiment was run:
* Download Wikipedia dump archived on 2008-01-03 (data were collected between 2008-03-17 and 2009-08-07)
* `conda create -n wikiextractor python=3.7` (installation failed when using python 3.8, so using a different environment here)
* `conda activate wikiextractor`
* `pip install wikiextractor`
* `wikiextractor -o ~/Dropbox/data/wikipedia/text/2008-01-03/ ~/Dropbox/data/wikipedia/dumps/enwiki-20080103-pages-articles.xml`

A few articles from the 2008 version didn't match the item well and were taken from the 2015-02-19 version instead:
* Download Wikipedia dump archived on 2015-02-19
* `wikiextractor -o ~/Dropbox/data/wikipedia/text/2015-02-19/ ~/Dropbox/data/wikipedia/dumps/enwiki-20150219-pages-articles.xml`


### Get text for each item

Install yet another environment to avoid dependency issues:
* `conda create -n cfr_use python=3.8`
* `conda activate cfr_use`
* `pip install wikivector`

Get text for the 2008 version:
* `wiki_header ~/Dropbox/data/wikipedia/text/2008-01-03`
* `wiki_check_map ~/Dropbox/data/wikipedia/text/2008-01-03/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/item_map.csv`
* `export_articles ~/Dropbox/data/wikipedia/text/2008-01-03/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/item_map.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles`
* `wiki_remove_tags ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles_edited`

Get text for the 2015 version and copy just the improved articles:
* `wiki_header ~/Dropbox/data/wikipedia/text/2015-02-19`
* `wiki_check_map ~/Dropbox/data/wikipedia/text/2015-02-19/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/item_map.csv`
* `export_articles ~/Dropbox/data/wikipedia/text/2015-02-19/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/item_map.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/articles`
* `cp ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/articles/{BIG\ BEN,GATEWAY\ ARCH,WASHINGTON\ SQUARE\ ARCH,SUPREME\ COURT}.txt ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles_edited`


### Create model weight patterns

* `embed_articles ~/Dropbox/work/dcmr/cfr/wiki2use/item_map.csv ~/Dropbox/work/dcmr/cfr/wiki2use/articles_edited ~/Dropbox/work/dcmr/cfr/wiki2use/vectors.hdf5`
* Run `dcmr/jupyter/create_patterns.ipynb` to generate `~/Dropbox/work/dcmr/cfr/cfr_patterns.hdf5`
* Run `dcmr/jupyter/plot_schematic.ipynb` to generate a schematic illustrating the different components of context
* Run `dcmr/jupyter/plot_sem.ipynb` to create plots illustrating the semantic similarity model and sample weight matrices


## Simulation analysis 1 (components of context)

Set up a Python virtual environment on the computer or cluster you are running on. Edit the `.profile` file to activate your Python environment and define STUDYDIR to point to the main simulation directory (with a subdirectory called `cfr`). The `$STUDYDIR/cfr` directory must contain a `cfr_data.csv` file with free-recall data and a `cfr_patterns.hdf5` file with network weights for the model for each item. Fit results will be saved in `$STUDYDIR/cfr/fits/$fit/$model`, where `$fit` is specified when running the scripts and `$model` is constructed based on the model specification.

* Print commands to run parameter searches for the 7 model variants
  * `dcmr-plan-fit cfr v5 loc,cat,use,loc-cat,loc-use,cat-use,loc-cat-use none --sublayers -t 0.000010 -n 5 -j 68 -r 50`
* Run cross-validation for model comparison purposes
  * `dcmr-plan-xval cfr v5 loc,cat,use,loc-cat,loc-use,cat-use,loc-cat-use none --sublayers -t 0.000010 -k session -n 5 -j 68`
* Make HTML reports for the fits
  * `models=$(echo cmrs_fcf-{loc,cat,use,loc-cat,loc-use,cat-use,loc-cat-use} | tr ' ' ,)`
  * `dcmr-plan-plot-fit cfr v5 $models`
* Plot fitted behavior
  * Run `dcmr/jupyter/plot_model_fit_sim1.ipynb`
* Plot model comparison
  * Run `dcmr/jupyter/plot_model_comp_sim1.ipynb`


## Simulation analysis 2 (context updating)

* Context updating rate (beta) can vary between sublayers of context
  * `dcmr-plan-fit cfr v5 loc-cat-use none --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -r 50`
  * `dcmr-plan-xval cfr v5 loc-cat-use none --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -k session`
* All combinations of restricted beta parameters for the distributed sublayers
  * `fixed=$(dcmr_restricted_models)`
  * `dcmr-plan-fit cfr v5 loc-cat-use none --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -r 50 -f $fixed`
  * `dcmr-plan-xval cfr v5 loc-cat-use none --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -k session -f $fixed`
* The MP16 model (context only has localist units, but item-item associations can influence recall)
  * `dcmr-plan-fit cfr v5 loc cat-use --sublayers -n 5 -j 68 -t 0.000010 -r 50`
  * `dcmr-plan-xval cfr v5 loc cat-use --sublayers -n 5 -j 68 -t 0.000010 -k session`

## Simulation analysis 3 (decoding)

* Classification
  * Aperture-format pattern MAT-files were exported to a simpler pair of files, `sub-XXX_events.csv` and `sub-XXX_pattern.txt`. The CSV file can then be read into a Pandas DataFrame and the text file can be read into a numpy array. I don't know what script I used to do this. But it would have involved loading each pattern, using something like `get_dim(pat.dim, 'ev')` to get the events, converting to Psifr format, and writing them out. Saving the pattern would just involve accessing the pattern using something like `get_pattern(pat)` and writing using the Matlab save function.
  * EEG pattern classification cross-validation to get classifier evidence for each category on each trial:
    * `cfr-decode-eeg ~/Dropbox/work/dcmr/cfr/eeg/study_patterns/export ~/Dropbox/work/dcmr/cfr/eeg/decode/logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`
  * Context pattern classification based on USE sublayer (including the same events included in the EEG data):
    * `cfr-decode-context ~/Dropbox/work/dcmr/cfr/cfr_eeg_mixed.csv ~/Dropbox/work/dcmr/cfr/cfr_patterns.hdf5 ~/Dropbox/work/dcmr/cfr/fits/v5/cmrs_fcf-loc-cat-use_sl-B_enc-B_rec_fix-B_rec_cat1-B_rec_use1 ~/Dropbox/work/dcmr/cfr/eeg/decode/logreg_pmvpa_r10/ use logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`

* Classification statistics
  * `jupyter/plot_class_context.ipynb`
  * `jupyter/plot_class_eeg.ipynb`

