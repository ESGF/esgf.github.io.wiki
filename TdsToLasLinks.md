
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **MOVE**. |
| The content of this page will be revised and moved to one or more other pages in the new wiki structure. |



One data set catalog looks like this. The LAS links to keep and to eliminate
are denoted with comments. <!-- LAS Keep this link. --> and <!-- LAS Remove
this link. --> ![:-\)](http://esgf.org/media/images/wiki/smile.png)

So in the end there is only the one link for the data set and it leads to an
LAS interface that allows access to all of the variables in the data set, with
the first one in the data set selected by default.

    
    
    <?xml version="1.0" encoding="UTF-8"?>
    <catalog xmlns="http://www.unidata.ucar.edu/namespaces/thredds/InvCatalog/v1.0" xmlns:xlink="http://www.w3.org/1999/xlink" name="TDS configuration file" version="1.0.1">
      <service name="gridded" serviceType="OPENDAP" base="/thredds/dodsC/">
        <property name="requires_authorization" value="false" />
        <property name="application" value="Web Browser" />
      </service>
      <service name="LASatJPL" serviceType="LAS" base="http://esg-datanode.jpl.nasa.gov/las/getUI.do">
        <property name="requires_authorization" value="false" />
        <property name="application" value="Web Browser" />
      </service>
      <service name="fileservice" serviceType="Compound" base="">
        <service name="TDSatJPL" serviceType="HTTPServer" base="/thredds/fileServer/">
          <property name="requires_authorization" value="true" />
          <property name="application" value="Web Browser" />
          <property name="application" value="Web Script" />
        </service>
        <service name="OpenDAPatJPL" serviceType="OPENDAP" base="/thredds/dodsC/">
          <property name="requires_authorization" value="false" />
          <property name="application" value="Web Browser" />
        </service>
      </service>
      <service name="HRMatPCMDI" serviceType="SRM" base="srm://host.sample.gov:6288/srm/v2/server?SFN=/archive.sample.gov/">
        <property name="requires_authorization" value="false" />
      </service>
      <property name="catalog_version" value="2" />
      <dataset name="obs4MIPs REMSS AMSRE L3 Monthly Data" ID="obs4MIPs.REMSS.AMSRE.mon.v1" restrictAccess="esg-user">
        <property name="dataset_id" value="obs4MIPs.REMSS.AMSRE.mon" />
        <property name="dataset_version" value="1" />
        <property name="dataset_id_template_" value="%(project)s.%(institute)s.%(source_id)s.%(time_frequency)s" />
        <property name="project" value="obs4MIPs" />
        <property name="product" value="observations" />
        <property name="realm" value="ocean" />
        <property name="variable" value="tos" />
        <property name="time_frequency" value="mon" />
        <property name="data_structure" value="grid" />
        <property name="institute" value="REMSS" />
        <property name="source_id" value="AMSRE" />
        <property name="version" value="" />
        <property name="processing_level" value="L3" />
        <property name="experiment" value="obs" />
        <property name="model" value="Obs-AMSRE" />
        <property name="creation_time" value="2012-04-11 13:54:25" />
        <variables vocabulary="CF-1.0">
          <variable name="tosNobs" vocabulary_name="Sea Surface Temperature Number of Observations" units="1">Sea Surface Temperature Number of Observations</variable>
          <variable name="tosStderr" vocabulary_name="Sea Surface Temperature Standard Error" units="K">Sea Surface Temperature Standard Error</variable>
          <variable name="tos" vocabulary_name="sea_surface_temperature" units="K">Sea Surface Temperature</variable>
        </variables>
        <metadata inherited="true">
          <dataType>GRID</dataType>
          <dataFormat>NetCDF</dataFormat>
        </metadata>
        <!-- LAS Keep this link. -->
        <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.v1" serviceName="LASatJPL" dataFormat="NetCDF" />
        <dataset name="tosNobs_AMSRE_L3_v7_200206-201012.nc" ID="obs4MIPs.REMSS.AMSRE.mon.v1.tosNobs_AMSRE_L3_v7_200206-201012.nc" urlPath="esg_dataroot/obs4MIPs/observations/ocean/tosNobs/mon/grid/REMSS/AMSRE/v20111031/tosNobs_AMSRE_L3_v7_200206-201012.nc" restrictAccess="esg-user">
          <serviceName>TDSatJPL</serviceName>
          <dataSize units="Mbytes">26.72</dataSize>
          <property name="file_id" value="obs4MIPs.REMSS.AMSRE.mon.tosNobs_AMSRE_L3_v7_200206-201012.nc" />
          <property name="file_version" value="1" />
          <property name="size" value="26722112" />
          <property name="tracking_id" value="20fbfb71-3790-483a-bba8-1ec219d9b8f8" />
          <property name="mod_time" value="2011-10-25 11:53:50" />
          <property name="checksum" value="fb6d2175846a3aee8ba006bf84a357d9" />
          <property name="checksum_type" value="MD5" />
          <variables vocabulary="CF-1.0">
            <variable name="tosNobs" vocabulary_name="Sea Surface Temperature Number of Observations" units="1">Sea Surface Temperature Number of Observations</variable>
          </variables>
          <access urlPath="esg_dataroot/obs4MIPs/observations/ocean/tosNobs/mon/grid/REMSS/AMSRE/v20111031/tosNobs_AMSRE_L3_v7_200206-201012.nc" serviceName="OpenDAPatJPL" dataFormat="NetCDF" />
        </dataset>
        <dataset name="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation" ID="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation" restrictAccess="esg-user">
          <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation" />
          <variables vocabulary="CF-1.0">
            <variable name="tosNobs" vocabulary_name="Sea Surface Temperature Number of Observations" units="1">Sea Surface Temperature Number of Observations</variable>
          </variables>
          <metadata inherited="true">
            <geospatialCoverage>
              <northsouth>
                <start>-89.5</start>
                <size>179.0</size>
                <units>degrees_north</units>
              </northsouth>
              <eastwest>
                <start>1.0</start>
                <size>359.0</size>
                <units>degrees_east</units>
              </eastwest>
            </geospatialCoverage>
            <timeCoverage>
              <start>2002-06-16T00:00:00</start>
              <end>2010-12-16T12:00:00</end>
            </timeCoverage>
          </metadata>
          <!-- LAS Remove this link. -->
          <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation" serviceName="LASatJPL" dataFormat="NetCDF" />
          <dataset name="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation - Subset 1" ID="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation.1" urlPath="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation.1" restrictAccess="esg-user">
            <serviceName>gridded</serviceName>
            <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation.1" />
            <property name="time_delta" value="1 month" />
            <property name="calendar" value="standard" />
            <property name="start" value="2002-6-1 0:0:0.0" />
            <property name="time_length" value="103" />
            <!-- LAS Remove this link. -->
            <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tosNobs.1.aggregation.1" serviceName="LASatJPL" dataFormat="NetCDF" />
          </dataset>
        </dataset>
        <dataset name="tosStderr_AMSRE_L3_v7_200206-201012.nc" ID="obs4MIPs.REMSS.AMSRE.mon.v1.tosStderr_AMSRE_L3_v7_200206-201012.nc" urlPath="esg_dataroot/obs4MIPs/observations/ocean/tosStderr/mon/grid/REMSS/AMSRE/v20111031/tosStderr_AMSRE_L3_v7_200206-201012.nc" restrictAccess="esg-user">
          <serviceName>TDSatJPL</serviceName>
          <dataSize units="Mbytes">26.72</dataSize>
          <property name="file_id" value="obs4MIPs.REMSS.AMSRE.mon.tosStderr_AMSRE_L3_v7_200206-201012.nc" />
          <property name="file_version" value="1" />
          <property name="size" value="26721732" />
          <property name="tracking_id" value="c4d33605-753d-4f0b-a4d2-7a85c621476c" />
          <property name="mod_time" value="2011-10-31 13:06:43" />
          <property name="checksum" value="2714a239aa3e6159b9acef0995b0b668" />
          <property name="checksum_type" value="MD5" />
          <variables vocabulary="CF-1.0">
            <variable name="tosStderr" vocabulary_name="Sea Surface Temperature Standard Error" units="K">Sea Surface Temperature Standard Error</variable>
          </variables>
          <access urlPath="esg_dataroot/obs4MIPs/observations/ocean/tosStderr/mon/grid/REMSS/AMSRE/v20111031/tosStderr_AMSRE_L3_v7_200206-201012.nc" serviceName="OpenDAPatJPL" dataFormat="NetCDF" />
        </dataset>
        <dataset name="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation" ID="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation" restrictAccess="esg-user">
          <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation" />
          <variables vocabulary="CF-1.0">
            <variable name="tosStderr" vocabulary_name="Sea Surface Temperature Standard Error" units="K">Sea Surface Temperature Standard Error</variable>
          </variables>
          <metadata inherited="true">
            <geospatialCoverage>
              <northsouth>
                <start>-89.5</start>
                <size>179.0</size>
                <units>degrees_north</units>
              </northsouth>
              <eastwest>
                <start>1.0</start>
                <size>359.0</size>
                <units>degrees_east</units>
              </eastwest>
            </geospatialCoverage>
            <timeCoverage>
              <start>2002-06-16T00:00:00</start>
              <end>2010-12-16T12:00:00</end>
            </timeCoverage>
          </metadata>
          <!-- LAS Remove this link. -->
          <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation" serviceName="LASatJPL" dataFormat="NetCDF" />
          <dataset name="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation - Subset 1" ID="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation.1" urlPath="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation.1" restrictAccess="esg-user">
            <serviceName>gridded</serviceName>
            <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation.1" />
            <property name="time_delta" value="1 month" />
            <property name="calendar" value="standard" />
            <property name="start" value="2002-6-1 0:0:0.0" />
            <property name="time_length" value="103" />
            <!-- LAS Remove this link. -->
            <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tosStderr.1.aggregation.1" serviceName="LASatJPL" dataFormat="NetCDF" />
          </dataset>
        </dataset>
        <dataset name="tos_AMSRE_L3_v7_200206-201012.nc" ID="obs4MIPs.REMSS.AMSRE.mon.v1.tos_AMSRE_L3_v7_200206-201012.nc" urlPath="esg_dataroot/obs4MIPs/observations/ocean/tos/mon/grid/REMSS/AMSRE/v20111031/tos_AMSRE_L3_v7_200206-201012.nc" restrictAccess="esg-user">
          <serviceName>TDSatJPL</serviceName>
          <dataSize units="Mbytes">26.72</dataSize>
          <documentation type="summary" xlink:href="http://esg-datanode.jpl.nasa.gov/thredds/fileServer/esg_dataroot/obs4MIPs/technotes/tosTechNote_AMSRE_L3_v7_200206-201012.pdf" xlink:title="AMSRE Sea Surface Temperature Technical Note" />
          <property name="file_id" value="obs4MIPs.REMSS.AMSRE.mon.tos_AMSRE_L3_v7_200206-201012.nc" />
          <property name="file_version" value="1" />
          <property name="size" value="26722020" />
          <property name="tracking_id" value="2e41e817-3a79-485a-8336-7993544aee62" />
          <property name="mod_time" value="2011-10-25 11:53:49" />
          <property name="checksum" value="9afef341c242b8b7d7ce13da0f1463e7" />
          <property name="checksum_type" value="MD5" />
          <variables vocabulary="CF-1.0">
            <variable name="tos" vocabulary_name="sea_surface_temperature" units="K">Sea Surface Temperature</variable>
          </variables>
          <access urlPath="esg_dataroot/obs4MIPs/observations/ocean/tos/mon/grid/REMSS/AMSRE/v20111031/tos_AMSRE_L3_v7_200206-201012.nc" serviceName="OpenDAPatJPL" dataFormat="NetCDF" />
        </dataset>
        <dataset name="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation" ID="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation" restrictAccess="esg-user">
          <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation" />
          <variables vocabulary="CF-1.0">
            <variable name="tos" vocabulary_name="sea_surface_temperature" units="K">Sea Surface Temperature</variable>
          </variables>
          <metadata inherited="true">
            <geospatialCoverage>
              <northsouth>
                <start>-89.5</start>
                <size>179.0</size>
                <units>degrees_north</units>
              </northsouth>
              <eastwest>
                <start>1.0</start>
                <size>359.0</size>
                <units>degrees_east</units>
              </eastwest>
            </geospatialCoverage>
            <timeCoverage>
              <start>2002-06-16T00:00:00</start>
              <end>2010-12-16T12:00:00</end>
            </timeCoverage>
          </metadata>
          <!-- LAS Remove this link. -->
          <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation" serviceName="LASatJPL" dataFormat="NetCDF" />
          <dataset name="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation - Subset 1" ID="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation.1" urlPath="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation.1" restrictAccess="esg-user">
            <serviceName>gridded</serviceName>
            <property name="aggregation_id" value="obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation.1" />
            <property name="time_delta" value="1 month" />
            <property name="calendar" value="standard" />
            <property name="start" value="2002-6-1 0:0:0.0" />
            <property name="time_length" value="103" />
            <access urlPath="?catid=893EB2D5C79AD40EE2436A3F118649CE_ns_obs4MIPs.REMSS.AMSRE.mon.tos.1.aggregation.1" serviceName="LASatJPL" dataFormat="NetCDF" />
          </dataset>
        </dataset>
      </dataset>
    </catalog>

ESGF_Wiki: TdsToLasLinks (last edited 2012-05-03 22:24:45 by  [
