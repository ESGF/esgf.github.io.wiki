
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **MOVE**. |
| The content of this page will be revised and moved to one or more other pages in the new wiki structure. |


##  Download

  * [ Repo ](http://www-pcmdi.llnl.gov/dist/externals/) : Find the esgcet packages here 

##  Tutorials

  * [ Publication tutorial ](http://esg-pcmdi.llnl.gov/internal/esg-data-node-documentation/CMIP5_publication_tutorial.ppt/view) : The first introduction you should read regarding ESGF publication. 

  * [ Publication scripts ](http://www2-pcmdi.llnl.gov/Members/bdrach/.personal/esg-publication-scripts/) : description on the scripts that are part of the publication package. 

  * [ Configuration Reference ](http://www2-pcmdi.llnl.gov/Members/bdrach/.personal/esg-publisher-configuration) : description on the main configuration file (normally at ` $HOME/.esgcet/esg.ini ` ) 

###  other resources

  * [ Notes@ORNL ](http://users.nccs.gov/~fwang2/esg/esgpublish.pdf)

##  Data Model

The publisher records all datasets available at the data node in the postgres
database. The schema is defined in the ` esgcet.model ` package using the [
SQLAlchemy ](http://sqlalchemy.org) object relational mapper. The schema is
summarised below using UML. 

###  Current Schema

![ESG Publisher v1 DB schema](http://esgf.org/media/images/wiki/Publisher_ERD.png)

###  Version 2 schema

Version 2 will support full CRUD operations and versioning.

![ESG Publisher v2 DB schema](http://esgf.org/media/images/wiki/Publisher_ERD_v2.png)

##  THREDDS Catalogues

 TODO:  detail the format of the THREDDS catalogues created by ` esgpublish ` . 

