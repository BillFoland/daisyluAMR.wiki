# daisyluAMR

Hold off until this is tested (10/6/17)

Installation
---


install git lfs (large file storage)
https://git-lfs.github.com/
  
download Illinois wikifier
https://cogcomp.org/page/software_view/Wikifier

install keras with tensorflow
https://www.pyimagesearch.com/2016/11/14/installing-keras-with-tensorflow-backend/

install smatch 
https://github.com/snowblink14/smatch

modify system/daisylu_config.py to contain paths for your setup

    # Modify these settings for your system (mac or linux or both)
    if (platform.system() == 'Darwin'): #mac settings
        # path to python 2.7 executable
        paths['python']       = '/Users/bill_foland/anaconda/bin/python '  
        # path to Illinois wikifier
        paths['Wikifier2013'] = '/Users/bill_foland/Wikifier2013'
        # command line to run smatch
        paths['smatchCommand'] = 'python ../../smatch_2.0/smatch.py'
    else: # linux settings
        # path to python 2.7 executable
        paths['python']       = 'python '   
        # path to Illinois wikifier
        paths['Wikifier2013'] = '/home/bill/Wikifier2013'
        # command line to run smatch
        paths['smatchCommand'] = 'python /home/bill/smatch_2.0/smatch.py'



Test
----

A set of files is provided to check installation and to demonstrate the format for
sentence files and golden (eg. human generated) AMRs used to check parser output.  These are very short excerpts from the Little Prince corpus from https://amr.isi.edu/download.html.

To run the test:

    cd system
    python daisylu_main.py

The system should run all five networks and create a file containing the AMR for each sentence, and then use smatch to compare parser output with golden output.  This should result in a smatch score of around 0.6519 

sqlite, pandas, other python packages based on runtime errors





