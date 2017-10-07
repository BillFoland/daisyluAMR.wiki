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


Test
----

a set of files is provided, one with sentences and ids, the other with human generated AMR.

cd system
python daisylu_main.py

should result in a smatch score of around 0.6519 

sqlite, pandas, other python packages based on runtime errors





