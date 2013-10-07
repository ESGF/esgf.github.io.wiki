
##  Peer-To-Peer System Demonstration, GO-ESSP Conference Call, 24th January
2012

Demo sites:

  * [ http://pcmdi9.llnl.gov/ ](http://pcmdi9.llnl.gov/) (release version of web portal UI) 

  * [ http://esg-datanode.jpl.nasa.gov/ ](http://esg-datanode.jpl.nasa.gov/) (beta version of web portal UI, includes additional functionality still under testing) 

** Searching from the web portal UI **

  * From the home page, searching for "*" will return all datasets within the federation (no replicas, latest version only) 
  * Searching for "cmip5" will return all datasets that match "cmip5" in any metadata field 
  * _ NOTE: The search is distributed and inherently consistent: the same search will return the same results at all sites. Also, when a node is unavailable, it will be automatically taken off the grid, and its datasets not included in the search results at any of the nodes _ . 

  * A local only search can be performed by switching off the distributed flag 
  * Facets can be used to constraint the search: 
    * Support for all standard CMIP5 facets (Model, Experiment, Variable, Variable Long name, Ensemble etc.) 
    * Additional Experiment Family facet requested by scientists, allows searching of data across similar experiments 
    * Facets to support observations: Project, Instrument 
  * _ NOTE: inserting new search facets to support a custom project is incredibly easy: all properties in THREDDS catalogs are automatically harvested and become available for searching, and the new facets can be exposed in the web UI by editing a single configuration file. _

  * Instead of facets, may use shortcut expressions in text search: "project:CMIP5 AND model:INM-CM4" 
  * Search UI contains link to help page with examples on search syntax 
  * When available, search results hyperlink directly to LAS visualization (for example, search for project=obs4MIPs) 
  * When available, search results hyperlink to download of technical notes and other documentation (for example search for project=obs4MIPs at JPL) 

** Downloading data through the Data Cart **

  * Science use case: compare "Air Temperature" between models and observations. Search for text="air temperature", Model=Obs-AIR or Model=INM-CM4, add one dataset each to the data cart, click on "Data Cart" tab. 
  * Data cart functionality: 
    * Download each single file individually via HTTP link 
    * Access OpenDAP subsetting interface, when OpenDAP access is available 
    * Download files via Globus Online, when GridFTP access is available 
    * Download technical notes close to each file, if available (see for example, 'AIRS' dataset at JPL) 
    * Generate wget scripts across datasets and sites 
  * The wget script can be interrupted and will restart from the last point, and will valid the checksums if available. 

** Searching, wget-scripting via REST API **

  * _ Note: all system functionality for searching and generating wget scripts is exposed through RESTful APIs - can be coded and scripted by power users. _

  * Science use case: download all model datasets containing Specific Humidity, monthly means, for all decadal experiments - across all sites, models, ensembles 
  * Start by figuring out how many such datasets are in the system (1509 at the time of this writing) 
    * [ http://pcmdi9.llnl.gov/esg-search/search?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble ](http://pcmdi9.llnl.gov/esg-search/search?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble)

  * Decide to download one model at a time 
    * [ http://pcmdi9.llnl.gov/esg-search/search?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble&model=MPI-ESM-LR ](http://pcmdi9.llnl.gov/esg-search/search?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble&model=MPI-ESM-LR)

  * Generate the wget script for files 
    * [ http://pcmdi9.llnl.gov/esg-search/wget?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble&model=MPI-ESM-LR ](http://pcmdi9.llnl.gov/esg-search/wget?project=CMIP5&time_frequency=mon&experiment_family=Decadal&variable=hus&latest=true&replica=false&facets=model,experiment,ensemble&model=MPI-ESM-LR)

  * Other examples: 
    * search by file tracking id: [ http://pcmdi9.llnl.gov/esg-search/search?type=File&tracking_id=2209a0d0-9b77-4ecb-b2ab-b7ae412e7a3f ](http://pcmdi9.llnl.gov/esg-search/search?type=File&tracking_id=2209a0d0-9b77-4ecb-b2ab-b7ae412e7a3f)

    * search by checksum: [ http://pcmdi9.llnl.gov/esg-search/search?type=File&checksum=cbff465c9cd8c9833fd7b85235be2d47 ](http://pcmdi9.llnl.gov/esg-search/search?type=File&checksum=cbff465c9cd8c9833fd7b85235be2d47)

  * _ NOTE: the search RESTful API is the reference implementation of the commonly agreed API established by the ESGF search working group, and it is fully documented on the ESGF wiki _ : 

    * [ ESGF Search API ](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Search_API)

    * [ ESGF Search Service Implementation ](https://github.com/ESGF/esgf.github.io/wiki/ESGF_Search_Service)

** Replicas and Versions **

  * The JPL beta portal UI allows to return a count of all the dataset replicas and versions in the system by checking the "All Replicas", "All Versions" checkboxes 
  * _ Note: the default search behavior is to find the latest version of all datasets matching the search constraints across all nodes, but excluding replicas. Versions and replicas will be displayed on demand, and will be automatically detected when a dataset is added to the data cart. _

  * Execute a text search for "cmip5.output1.MPI-M.MPI-ESM-P.abrupt4xCO2.mon.ocean.Omon.r1i1p1": checking the "All Versions" box shows two versions. If needed, the older version can be added to the data cart and downloaded. 
  * Execute a text search for "cmip5.output1.NCC.NorESM1-M.historicalExt.6hr.atmos.6hrLev.r2i1p1": checking the "All Replicas" box will identify a master and a replica. If needed, the replica can be added to the data cart and downloaded. 

** Other functionality to be demoed at another time **

  * Access to CMIP5/Metafor model metadata 
  * Administrator dashboard 
  * Client access via APIs: 
    * UV-CDAT 
    * DML 
    * Globus Online 
  * Shell-based access 

