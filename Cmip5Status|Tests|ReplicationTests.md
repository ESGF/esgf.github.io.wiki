  * [ Attachments ](https://github.com/ESGF/esgf.github.io/wiki/Cmip5Status|Tests|ReplicationTests.md)
  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

##  Replication Tests

A test compliance matrix is populated for each gateway pair A, B where
gateway B replicates a dataset from gateway A.

##  Prerequisites

Each participant in the test should make available 2 datasets:

  1. Trivial 1-file dataset: default datanode test dataset ` pcmdi.*.test.mytest `

  2. Medium-sized dataset using the DRS vocabulary (ideally realistic CMIP5 data) 

Each participant must have a GridFTP server with the BDM security  callout
(See Cmip5DataNode/BDMSecurityDatanodeAdminGuide). The test  datasets must be
published with GridFTP service endpoints pointing to  this GridFTP server.

##  Phases

Replication is can be divided into 3 stage with optional extensions:

  1. Replica discovery 
  2. Data movement 
  3. Replica verification and publication 

Extensions

  1. Replica metadata harvesting 
  2. Version managment 

###  Phase 1

Gateway B checks it can query gateway A and retrieves a replication file for
the test dataset.

  1. metadata query from gateway B on gateway A succeeds 
    * ` esgquery_gateway&#160;\--service-url&#160;<GW-A-remoteMetadataService>&#160;\--experiments `

    * ` esgquery_gateway&#160;\--service-url&#160;<GW-A-remoteMetadataService>&#160;\--list&#160;<test-dataset-id> `

  2. ` esgreplicate.py&#160;<test-dataset-id> ` produces valid DBM-XML or GUC output file. URLs in output file match THREDDS catalog. 

###  Phase 2

Data is copied from A to B with a GridFTP client.

  1. Gateway B gets client certificate with BDM role from it's myproxy server. 
  2. ` globus-url-copy&#160;\--list&#160;<url> ` succeeds to gateway A with these credentials. 

  3. BDM or globus-url-copy is invoked to transfer the data resulting in the correct files being downloaded -- check filenames, file sizes and checksums match (how much of this is done by esgpublishreplica.py in phase 3?) 

###  Phase 3

The replica is verified and republished at Gateway B.

  1. ` esgpublishreplica.py&#160;scan ` action succeeds 

    * ` esglist_files&#160;<dataset-id> ` shows dataset is in the publisher. 

  2. ` esgpublishreplica.py&#160;catalog ` action succeeds 

    * THREDDS catalog generated 
  3. ` esgpublishreplica.py&#160;compare ` action succeeds 

  4. ` esgpublishreplica.py&#160;publish ` action succeeds 

    * data is visible at Gateway B 

###  Extensions

####  Metadata harvesting of replicas

  1. Gateway A harvests RDF from Gateway B 
  2. Gateway A displays replica in UI 
  3. User can search for dataset on gateway A and navigate to the replica on gateway B 
  4. User can search for dataset on gateway B and navigate to the original on gateway A 

####  Version management

TODO

We must verify the version of the dataset is the same on the original and the
replica.

If B is using drslib to manage multiple versions drslib must be run on  the
data before esgpublishreplica.py. How does this affect catalog  verification?

A further test would be to replicate the second version of a dataset  with 2
versions where version-1 is already replicated.

