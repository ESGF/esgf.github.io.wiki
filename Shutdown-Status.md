Node | URL | Admin | Status 
--- | --- | --- | ---
LLNL | pcmdi9.llnl.gov | Gavin Bell | up
BNU | | Qizhong Wu | 
MPI/DKRZ | | Stephan Kidermann | 
IPSL | | Sebastien Denvil |
NCI | | Ben Evans | 
BCC | | Min Wei | 
CCCma | | John Scinocca |
CNRM | | Eric Gerbier | 
EC-EARTH | | Alastair McKinstry | 
FIO | | Zhenya Song | 
NASA-GSFC | | Zed Pobre | down
MIROC | | Toshihiro Nemoto | 
NCC | | Ingo Bethke | 
NOAA-GFDL | | Serguei Nikonov | down
ORNL | | John Harney |
NCDC/NOMADS | | | down
DKRZ | | Stephan Kindermann |
BADC | | Stephen Pascoe | 
NSC-LIU | | Prashanth Dwarakanath | 
NASA-JPL | | Luca Cinquini | up
NOAA-ESRL | | Luca Cinquini | down
NASA-GISS | | Laura Carriere | down
NASA-GMAO-COLA | | Laura Carriere | down
NCEP | | Laura Carriere | 
NSF-DOE-NCAR | esgf01.nersc.gov | Shreyas Cholia |
NSF-DOE-NCAR | tds.ucar.edu | Gary Strand |
LASG-IAP | | Kangjun Chen |
LASG-CESS | | Kangjun Chen |
GCESS | | Qizhong Wu | 
NIMR/KMA | | Young Hwa Byun | 
PIK | esg.pik-potsdam.de | Matthias Büchner |
ASKBOT | ask.esgf.org | mattben | up
SITE | esgf.org | mattben | up
WIKI | github.com/ESGF/esgf.github.io/wiki | mattben | up

##Shutdown Issues

question | anwser
 --- | ---
Is rainbow.llnl.gov likely to be affected? The last time I checked, nodes could NOT successfully restart if rainbow was down as the federation trust certs are pulled from there. | Do this and you will be safe to restart your node at will `esg-node --set-auto-fetch-certs false`