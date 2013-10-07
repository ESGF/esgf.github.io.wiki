  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

Contents

  1. [ Download ](https://github.com/ESGF/esgf.github.io/wiki/.md)
  2. [ Tutorials ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    1. [ other resources ](https://github.com/ESGF/esgf.github.io/wiki/.md)
  3. [ Data Model ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    1. [ Current Schema ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    2. [ Version 2 schema ](https://github.com/ESGF/esgf.github.io/wiki/.md)
  4. [ THREDDS Catalogues ](https://github.com/ESGF/esgf.github.io/wiki/.md)

This page gives details of the way the ESG Publisher works.

##  Download

  * [ Repo ](https://github.com/ESGF/esgf.github.io/wiki/|dist|externals|.md) : Find the esgcet packages here 

##  Tutorials

  * [ Publication tutorial ](https://github.com/ESGF/esgf.github.io/wiki/|internal|esg-data-node-documentation|CMIP5_publication_tutorial.ppt|view.md) : The first introduction you should read regarding ESGF publication. 

  * [ Publication scripts ](https://github.com/ESGF/esgf.github.io/wiki/|Members|bdrach|.personal|esg-publication-scripts|.md) : description on the scripts that are part of the publication package. 

  * [ Configuration Reference ](https://github.com/ESGF/esgf.github.io/wiki/|Members|bdrach|.personal|esg-publisher-configuration.md) : description on the main configuration file (normally at ` $HOME/.esgcet/esg.ini ` ) 

###  other resources

  * [ Notes@ORNL ](https://github.com/ESGF/esgf.github.io/wiki/|~fwang2|esg|esgpublish.pdf.md)

##  Data Model

The publisher records all datasets available at the data node in the postgres
database. The schema is defined in the ` esgcet.model ` package using the [
SQLAlchemy ](https://github.com/ESGF/esgf.github.io/wiki/.md) object
relational mapper. The schema is summarised below using UML. [
EnterpriseArchitect
](https://github.com/ESGF/esgf.github.io/wiki/EnterpriseArchitect.md) source
of these diagrams is available on request from [ StephenPascoe
](https://github.com/ESGF/esgf.github.io/wiki/StephenPascoe.md) .

###  Current Schema

![ESG Publisher v1 DB schema](http://esgf.org/media/images/wiki/Publisher)

###  Version 2 schema

Version 2 will support full CRUD operations and versioning.

![ESG Publisher v2 DB schema](http://esgf.org/media/images/wiki/Publisher)

##  THREDDS Catalogues

** TODO: ** detail the format of the THREDDS catalogues created by ` esgpublish ` . 

