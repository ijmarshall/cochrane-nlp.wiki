1. Download BitTorrent Sync
2. Manually add these directories:
   * CDSR:   ***REMOVED***
   * Linked PDFs to CDSR:   ***REMOVED***
   * Linked Pubmed abstracts to CDSR:   ***REMOVED***
   * ClinicalTrials.gov drug trials:   ***REMOVED***

3. Clone the cochranenlp repo, and switch to dev branch:  
     `git clone git@github.com:ijmarshall/cochrane-nlp.git cochranenlp`  
     `cd cochranenlp`  
     `git checkout -b dev origin/dev`  

4. Add the directory containing cochranenlp to your python path by adding line like the following to .profile or .bash_profile file:  
    `export PYTHONPATH="/Users/iain/Code/pymod:$PYTHONPATH"`
