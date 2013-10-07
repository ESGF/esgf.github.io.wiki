
##  CMIP5 Transition Status

Upgraded: The data node software is at v1.3.2-9 or greater

IdP: Identity Provider

Tested: All download functionality has been tested: wget, download links,
gridftp (if applicable). Publication to both gateway-centric (e.g. pcmdi3) and
P2P index nodes has been tested.

Published to index: All datasets have been republished to a P2P index node

** Legend **

  * Test 1: upgraded to latest p2p software stack from "release", at least version 1.3.2 (Borough Park) 
  * Test 2: data crawled from a p2p index node, only relevant if data is not published directly to a p2p index node (a.k.a., if Test 3 is positive, please disregard Test 2). 
  * Test 3: data published to a p2p index node 
  * Test 4: can download data from browser with pcmdi3 openid 
  * Test 5: can download data from browser with pcmdi9 openid, and other p2p openids (must test at least one more) 
  * Test 6: can run wget script with pcmdi3 openid 
  * Test 7: can run wget script with pcmdi9 openid, and other p2p openids (must test at least one more) 

** Status Codes **

Red

Data cannot be downloaded

Yellow

Data can be downloaded with a legacy (pcmdi3) openid, not with a P2P openid

Green

Data can be downloaded with a legacy (pcmdi3) openid, and with (all) P2P
openids

Gray

Node is up to date, but is not a data node.

###  Table of ESGF Nodes

** Country **

** Node Host **

** Model **

** IdP **

** Notes **

Test1

Test2

Test3

Test4

Test5

Test6

Test7

Australia

esgnode1.nci.org.au

Csiro-Mk3.6.0, ACCESS1.0, ACCESS1.3

ANU

?

Y

N

Y

N

Y

N

Canada

dap.cccma.uvic.ca

CanAM4, CanCM4, CanESM2

PCMDI

China

esg.lasg.ac.cn

FGOALS-g2, FGOALS-gl, FGOALS-s2

PCMDI

China

bcccsm.cma.gov.cn

BCC-CSM1.1, BCC-CSM1.1(m)

PCMDI

Y

Y

N

Y

Y

Y

Y

China

esg.bnu.edu.cn

BNU-ESM

PCMDI

Y

Y

N

Y (with -i)

Y

Y

Y

China

cmip5.fio.org.cn

FIO-ESM

PCMDI

?

Y

N

Y

N

Y

N

France

esg.cnrm-game-meteo.fr

CNRM-CM5

IPSL

Y

\-

Y

Y

Y

Y

Y

France

esgf-node.ipsl.fr

Index

IPSL

PMIP3-TAMIP production data node and IPSL index node

Y

\-

Y

Y

YY

Y

YY

France

vesg.ipsl.fr

IPSL-CM5A-LR, IPSL-CM5A-MR, IPSL-CM5B-LR

IPSL

CMIP5 production data node

Y

\-

Y

Y

YY

Y

YY

France

vesg.ipsl.polytechnique.fr

obs4MIPs

IPSL

obs4MIPs production data node

Y

Y

N

Y

YY

Y

YY

Germany

bmbf-ipcc-ar5.dkrz.de

MPI-ESM-LR, MPI-ESM-MR, MPI-ESM-P

DKRZ

Y

Y

Y

Y

Y

Y

Germany

cmip3.dkrz.de

Replicas

DKRZ

Y

\-

Y

Y

Y

Y

Y

Germany

esgf-data.dkrz.de

Index

DKRZ

WDCC P2P

Y

Ireland

esg2.e-inis.ie

EC-EARTH

Italy

adm07.cmcc.it

CMCC-CM

CMCC

must use "-i" option

Y

Y

Y

Y

Y

Y

Y

Japan

dias-esg-nd.tkl.iis.u-tokyo.ac.jp

MIROC-ESM, MIROC-ESM-CHEM, MIROC4h, MIROC5, MRI-AGCM3.2H, MRI-AGCM3.2S, MRI-
CGCM3

PCMDI

Y

Y

N

Y

Y

Norway

norstore-trd-bio1.hpc.ntnu.no

NorESM1-M, NorESM1-ME

PCMDI

Y

Y

N

Y

Y

United Kingdom

cmip-dn1.badc.rl.ac.uk

HadCM3, HadGEM2-A, HadGEM2-CC, HadGEM2-ES

BADC

will be main P2P datanode. currently v1.4.0-15-gf717e28-devel

Y

Y

N

Y

Y

Y

Y

United States

pcmdi9.llnl.gov

INM-CM4

PCMDI

Y

N/A

Y

Y

YY

Y

YY

United States

esg-datanode.jpl.nasa.gov

obs4MIPs

JPL

Y

N/A

Y

Y

YY

Y

YY

United States

esgdata.gfdl.noaa.gov

GFDL-CM2.1, GFDL-CM3, GFDL-ESM2G, GFDL-ESM2M, GFDL-HIRAM-C180, GFDL-HIRAM-C360

PCMDI

Y

N/A

Y

Y

YY

Y

YY

United States

esgdata1.nccs.nasa.gov

CFSv2-2011, GEOS-5, GISS-E2-H, GISS-E2-R, obs4MIPs

NCCS

esgf-prod, Opendap/LAS not working

Y

N/A

Y

Y

YY

Y

YY

United States

esgf.nccs.nasa.gov

Index

NCCS

esgf-prod, index node only, no data

Y

United States

tds.ucar.edu

CCSM4, CESM1(BGC), CESM1(CAM5), CESM1(FASTCAM), CESM1(WACCM)

UCAR

N

Y

N

Y

NN

Y

NN

United States

esg-datanode.nersc.gov

CESM1(CAM5.1,FV2)

PCMDI

###  Data Nodes publishing to p2p Index Nodes

Institution

Data Node

Index Node

BCC

bcccsm.cma.gov.cn

pcmdi9.llnl.gov

BNU

esg.bnu.edu.cn

pcmdi9.llnl.gov

CCCMA

dapp2p.cccma.ec.gc.ca

pcmdi9.llnl.gov

CMCC

adm07.cmcc.it

adm07.cmcc.it

CNRM-CERFACS

esg.cnrm-game-meteo.fr

esgf-node.ipsl.fr

COLA-CFS

esgdata1.nccs.nasa.gov

esgf.nccs.nasa.gov

CSIRO-BOM, CSIRO-QCCCE

esgnode2.nci.org.au

esg2.nci.org.au

FIO

cmip5.fio.org.cn

pcmdi9.llnl.gov

ICHEC

esg2.e-inis.ie

esgf-index1.ceda.ac.uk

INM

pcmdi9.llnl.gov

pcmdi9.llnl.gov

IPSL

vesg.ipsl.fr

esgf-node.ipsl.fr

LASG-CESS, LASG-IAP, LASF-CESS

esg.lasg.ac.cn

pcmdi9.llnl.gov

MIROC

dias-esg-nd.tkl.iis.u-tokyo.ac.jp

pcmdi9.llnl.gov

MOHC

cmip-dn1.badc.rl.ac.uk

esgf-index1.ceda.ac.uk

MPI-M

bmbf-ipcc-ar5.dkrz.de

esgf-data.dkrz.de

MRI

dias-esg-nd.tkl.iis.u-tokyo.ac.jp

pcmdi9.llnl.gov

NASA-GISS, NASA GMAO

esgdata1.nccs.nasa.gov

esgf.nccs.nasa.gov

NCAR

tds.ucar.edu

esg-datanode.jpl.nasa.gov

NCC

norstore-trd-bio1.hpc.ntnu.no

pcmdi9.llnl.gov

NICAM

dias-esg-nd.tkl.iis.u-tokyo.ac.jp

pcmdi9.llnl.gov

NIMR-KMA

pcmdi9.llnl.gov

pcmdi9.llnl.gov

NOAA GFDL

esgdata.gfdl.noaa.gov

pcmdi9.llnl.gov

NSF-DOE-NCAR

tds.ucar.edu

esg-datanode.jpl.nasa.gov

Observations

esg-datanode.jpl.nasa.gov

esg-datanode.jpl.nasa.gov

