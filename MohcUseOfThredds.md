
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **DEPR**. |
| This page will be removed by May 1st 2014 unless we receive a specific request to keep it.  The content will be archived for recovery if necessary. |



##  MOHC use of the THREDDS catalogues

The MOHC download tool uses the THREDDS catalogues to determine what CMIP5
model data is known to ESG, where to get the data from, and some meta-data
about the files.

###  Assumptions OR the elements and attributes we use

We've made some assumptions - or come up with some 'rules' - on how ESG/CMIP5
use the THREDDS catalogues. We came up with these based on the DRS document
and viewing sample THREDDS catalogues rather than reading any THREDDS specs.
Some of the assumptions/rules we rely on may be safer than others.

Here are the assumptions I'm aware that we have made:

1. Each data node has a root catalogue (or master catalogue) at `
http://<servername>/thredds/esgcet/catalog.xml ` . In addition each node can
have an (optional second) root catalogue at `
http://<servername>/thredds/<project>/catalog.xml `

2. Each catalogRef element in the root/master catalogue is has an xlink:title
attribute which, if it begins with cmip5 or tamip, is the full DRS publication
version id, and an xlink:link attribute that points to the data set catalogue
(sub catalogue?) for that publication version dataset. (We ignore datasets
with titles not beginning with cmip5 or tamip - though this is configurable)

3. The publication version data set has a list of files and aggregations
contained within <dataset><dataset> </dataset></dataset> tags.

4. Any aggregations have a dataset ID attribute that  ends in 'aggregation'.
(we ignore these as we deal only with files)

5. A file can be fetched from the url `
http://<servername>/thredds/fileServer ` \+ the file_url attribute of the
dataset.

6. Every file dataset has size (in bytes) and tracking_id expressed as
THREDDS  <property name= value=> elements. The size should be reliable, and
the tracking_id the same as the one in the file (though in practice we only
use tracking_id to understand which of our _ own _ data has made it into ESG)

7. There are optional (at the moment) 'checksum' and 'checksum_type'
expressed as THREDDS property elements. The checksum should be reliable.

8. The file name inferred from the 'file_url' attribute is as described by
the DRS document, in particular the variable name is the first thing before a
'_'.

###  Other information

We maintain, by hand, a list of data nodes that store CMIP5 model data.

We maintain a local list of know publication version datasets, and
information on files within those publication version datasets.

Each day we go round the nodes, download the root THREDDS catalogue, and
compare this to the list of known publication version datasets. Any  new
datasets we fetch the THREDDS publication version dataset  information and
store it.

In most cases when users are looking for data they use our local list  of
publication version datasets and files, occasionally they will by  pass this
(e.g. if the data is very new) and do an 'real time' trawl  for the datasets
and files they are looking for.

We currently ignore replication by assigning a primary data node to each
institute. Ignore datasets from an institute not on its primary node.

ESGF_Wiki: MohcUseOfThredds (last edited 2012-02-29 09:15:27 by  [
