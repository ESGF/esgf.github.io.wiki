
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **DEPR**. |
| This page will be removed by May 1st 2014 unless we receive a specific request to keep it.  The content will be archived for recovery if necessary. |



#  THREDDS Catalogs Harvesting

An ESGF Node is capable of harvesting and exposing metadata from a variety of
sources, including THREDDS catalogs, OAI repositories, GCMD records and
others. The publishing framework is extensible: metadata from any source
repository can be harvested by writing a proper handler that knows to traverse
the repository, and how to parse its metadata.

##  THREDDS catalogs

The most common way of ingesting metadata into an ESGF Node is by parsing a
hierarchy of THREDDS catalogs. Parsing of the catalogs can be initiated either
by the ESGF Publisher application, or simply by invoking the ESGF class _
esg.search.publish.impl. PublishingServiceMain _ from
the command line. The following considerations apply:

  * Harvesting can be limited to a single catalog, or it can extend to parse the full hierarchy of catalogs with one single commands. 
  * When parsing a catalog, a single record of type _ "Dataset" _ will be created for the top-level dataset in the THREDDS catalog, while no records will be created for all enclosed (i.e. child) datasets. In other words, the catalog represents the unity of discovery for the system, so data providers should pay attention to creating catalogs with the same granularity that they want to be exposed to users when searching. Metadata associated with the top-level dataset will be harvested and ingested into the ESGS Solr system. Special metadata fields associated with the dataset need to be included in the catalog as  (name,value) properties  (see example), and can later be chosen as _ search facets _ in the ESGF web portal interface. A snippet of a THREDDS catalog for a top-level dataset is shone below. 
    
    
      <dataset name="obs4MIPs NASA-JPL AIRS L3 Monthly Data" ID="obs4MIPs.NASA-JPL.AIRS.mon.v1" restrictAccess="esg-user">
        <property name="dataset_id" value="obs4MIPs.NASA-JPL.AIRS.mon" />
        <property name="dataset_version" value="1" />
        <property name="dataset_id_template_" value="%(project)s.%(institute)s.%(source_id)s.%(time_frequency)s" />
        <property name="project" value="obs4MIPs" />
        <property name="product" value="observations" />
        <property name="realm" value="atmos" />
        <property name="variable" value="hus" />
        <property name="time_frequency" value="mon" />
        <property name="data_structure" value="grid" />
        <property name="institute" value="NASA-JPL" />
        <property name="source_id" value="AIRS" />
        <property name="version" value="" />
        <property name="processing_level" value="L3" />
        <property name="experiment" value="obs" />
        <property name="model" value="Obs-AIRS" />
        <variables vocabulary="CF-1.0">
          <variable name="husNobs" vocabulary_name="Specific Humidity Number of Observations" units="1">Specific Humidity Number of Observations</variable>
          <variable name="husStderr" vocabulary_name="Specific Humidity Standard Error" units="1">Specific Humidity Standard Error</variable>
          <variable name="taNobs" vocabulary_name="Air Temperature Number of Observations" units="1">Air Temperature Number of Observations</variable>
          <variable name="taStderr" vocabulary_name="Air Temperature Standard Error" units="K">Air Temperature Standard Error</variable>
          <variable name="hus" vocabulary_name="specific_humidity" units="1">Specific Humidity</variable>
          <variable name="ta" vocabulary_name="air_temperature" units="K">Air Temperature</variable>
        </variables>
        <metadata inherited="true">
          <dataType>GRID</dataType>
          <dataFormat>NetCDF</dataFormat>
        </metadata>
        <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.NASA-JPL.AIRS.mon.v1" serviceName="LASatJPL" dataFormat="NetCDF" />

  * A record of type "File" will be created for each single file preset in the catalog. All these _ "File" _ records are associated with the single top-level dataset for that catalog, and be assigned the exact same fields possessed by the _ Dataset _ (i.e. metadata.is inherited top-to-bottom), unless those fields already exist at the File level. In other words, metadata is inherited from the Dataset to the Files, but not overridden. This model allows searching files by any available facet such as _ experiment _ , _ model _ , and do execute file-specific searches. 

Note that because THREDDS does not distinguish between Datasets and Files, the
ESGF software relies on the presence of at the attribute  file_id=  to
recognize a file.

  * Records are ingested into Solr as a bulk operation that involves all records generated from the catalog (i.e. the top-lel Datset record and all File records). If anything fails during the processing of a catalog, no records from that catalog will be ingested. 

