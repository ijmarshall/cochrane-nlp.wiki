1. Download [BitTorrent Sync](https://www.getsync.com)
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
    `export PYTHONPATH="/Users/elisa/Documents/CompLing/evidenceBasedMedicine/cochranenlp:$PYTHONPATH"`

5. Install config parser:  
    `pip install configparser`

6. Create and customize the CNLP.INI file in the `cochranenlp` directory:  
`[Paths]`
`COCHRANE_REVIEWS_PATH = /Users/elisa/Documents/CompLing/evidenceBasedMedicine/CDSR/2013/`  
`PUBMED_ABSTRACTS_PATH = /Users/elisa/Documents/CompLing/evidenceBasedMedicine/LinkedPubMedAbstracts/`  
`CLINICAL_TRIALS_PATH = /Users/elisa/Documents/CompLing/evidenceBasedMedicine/CTGovTrials/`  
`PDF_PATH = /Users/elisa/Documents/CompLing/evidenceBasedMedicine/LinkedPDFs/`  
`# for agreement.py; the actual annotation files`  
`BASE_PATH = /Users/elisa/Documents/CompLing/evidenceBasedMedicine/cochranenlp/data/`  

7. For a quick sniff test, try viewing an abstract linked from the Cochrane DB:  
`python `  
`from cochranenlp.readers import biviewer`  
`b = biviewer.BiViewer()`  
`b[0]`  

