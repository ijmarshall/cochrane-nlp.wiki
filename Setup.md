1. Download BitTorrent Sync
2. Manually add these directories:
   * CDSR:   BIF4T3JK4VHVQ3HLEGX2QH62UEVBH7ALL
   * Linked PDFs to CDSR:   BRMCR6M5LRYKKDB4XYMRSCZM3FYNZJXUG
   * Linked Pubmed abstracts to CDSR:   BOFDIS5DG3UEQRZYHZOPBQVRX6Y3KCGVS
   * ClinicalTrials.gov drug trials:   BJKKC7JOUMIOAM2DDPFONA7BQOSHFPMAZ

3. Clone the cochranenlp repo, and switch to dev branch:  
     `git clone git@github.com:ijmarshall/cochrane-nlp.git cochranenlp`  
     `cd cochranenlp`  
     `git checkout -b dev origin/dev`  

4. Add the directory containing cochranenlp to your python path by adding line like the following to .profile or .bash_profile file:  
    `export PYTHONPATH="/Users/iain/Code/pymod:$PYTHONPATH"`
