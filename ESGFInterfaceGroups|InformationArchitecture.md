  * More Actions:  Raw Text  Print View  Delete Cache  \------------------------  Check Spelling  Like Pages  Local Site Map  \------------------------  Rename Page  Delete Page  \------------------------  Subscribe User  \------------------------  Remove Spam  Revert to this revision  Package Pages  Sync Pages  \------------------------  Load  Save  SlideShow 

Contents

  1. [ Information Architecture (Data Model) Group ](https://github.com/ESGF/esgf.github.io/wiki/)
    1. [ ESGF Catalog Proposal ](https://github.com/ESGF/esgf.github.io/wiki/)
      1. [ General encoding and format ](https://github.com/ESGF/esgf.github.io/wiki/)
      2. [ Document template ](https://github.com/ESGF/esgf.github.io/wiki/)
      3. [ Document Example ](https://github.com/ESGF/esgf.github.io/wiki/)
    2. [ Tools Required ](https://github.com/ESGF/esgf.github.io/wiki/)

#  Information Architecture (Data Model) Group

##  ESGF Catalog Proposal

The relationship between the ESGF data model and THREDDS would be  clarified
by defining an independent format for encoding the ESGF  information. This
format could then evolve independently of the  constraints of THREDDS XML to
include new features such as

  * Separating local access information from location-independent dataset information 
  * Generating dataset hashes for version tracking 
  * ... 

Each dataset-version can be represented by an ESGF catalog  document. From any
ESGF catalog a unique hash can be  calculated that is guarenteed to be unique
for that dataset-version  such that any changes to the data or immutable
metadata will change  the hash value.

Therefore we can make the following sorts of statements about ESGF dataset:

  * Dataset ` cmip5.EXAMPLE.MOHC.HadGEM2-ES.rcp45.mon.ocean.Omon.r1i1p1 ` at version ` 20111206 ` has a hash id of ` 4a58ddd7a9556c3375a02695953ece961805ade0 `

These dataset_id, version, hash mappings can be used to check  consistency of
data holdings at ESGF data centres and by users who  have downloaded data.

###  General encoding and format

ESGF catalogs are encoded as JSON documents with two main parts:  header and
body. The body contains information that is immutable  for a dataset_version,
including DRS facets and file checksums.  the header contains mutable
information plus a hash of a canonical  serialisation of the body.

The body is serialised according to these rules which are closely based  on
the canonicalisation descrived at [ http://wiki.laptop.org/go/Canonical_JSON
](https://github.com/ESGF/esgf.github.io/wiki/|go|Canonical_JSON) :

  1. strict addherance to the grammar at [ http://www.json.org ](https://github.com/ESGF/esgf.github.io/wiki/) (e.g. object keys must be quoted with '"', no trailing commas in members and elements), 

  2. no whitespace between JSON tokens, 
  3. all map keys are serialised in lexographically sorted order, 
  4. no floating-point values allowed (because of ambiguities in converting to/from ASCII), 
  5. no leading zeros in integers or the integer value minus 0, 
  6. only escaped characters for '\' and '"' are allowed and backslash must be encoded "\\\" 

###  Document template

The proposed document structure is:

    
    
    [   1](https://github.com/ESGF/esgf.github.io/wiki/) {
    [   2](https://github.com/ESGF/esgf.github.io/wiki/)     "header": {
    [   3](https://github.com/ESGF/esgf.github.io/wiki/)         //!TODO: I'm not sure we need this id
    [   4](https://github.com/ESGF/esgf.github.io/wiki/)         "id": "<some-identifier>",
    [   5](https://github.com/ESGF/esgf.github.io/wiki/)         "catalog_version": "0.0.1",
    [   6](https://github.com/ESGF/esgf.github.io/wiki/)         // body_hash is generated from a canonical serialisation of the "body" object. 
    [   7](https://github.com/ESGF/esgf.github.io/wiki/)         "body_hash": "<sha1-hash>",
    [   8](https://github.com/ESGF/esgf.github.io/wiki/)         "body_hash_type": "SHA1",
    [   9](https://github.com/ESGF/esgf.github.io/wiki/)         "created": "<utc-timestamp>",
    [  10](https://github.com/ESGF/esgf.github.io/wiki/)         "properties": {
    [  11](https://github.com/ESGF/esgf.github.io/wiki/)             "title": "<title>",
    [  12](https://github.com/ESGF/esgf.github.io/wiki/)             /* Other mutable facets could be declared here 
    [  13](https://github.com/ESGF/esgf.github.io/wiki/)                for converting to SOLr but should be in body.facets
    [  14](https://github.com/ESGF/esgf.github.io/wiki/)                if they are also in the NetCDF. 
    [  15](https://github.com/ESGF/esgf.github.io/wiki/)             */
    [  16](https://github.com/ESGF/esgf.github.io/wiki/)         },
    [  17](https://github.com/ESGF/esgf.github.io/wiki/)         // Details about services and other metadata can be given here
    [  18](https://github.com/ESGF/esgf.github.io/wiki/)         "links": {
    [  19](https://github.com/ESGF/esgf.github.io/wiki/)             'thredds': '<thredds-catalog-url>',
    [  20](https://github.com/ESGF/esgf.github.io/wiki/)         }
    [  21](https://github.com/ESGF/esgf.github.io/wiki/)     },
    [  22](https://github.com/ESGF/esgf.github.io/wiki/)     "body": {
    [  23](https://github.com/ESGF/esgf.github.io/wiki/)         // The dot-separated DRS dataset_id minus version
    [  24](https://github.com/ESGF/esgf.github.io/wiki/)         "dataset_id": "<dataset_id>",
    [  25](https://github.com/ESGF/esgf.github.io/wiki/)         // The version string without "v" prefix (YYYYMMDD for CMIP5)
    [  26](https://github.com/ESGF/esgf.github.io/wiki/)         "version": "<version>",
    [  27](https://github.com/ESGF/esgf.github.io/wiki/)         /* All immutable facets.  I.e. facets that are part of the dataset_id,
    [  28](https://github.com/ESGF/esgf.github.io/wiki/)            are baked into the NetCDF metadata or are otherwise considered immutable.
    [  29](https://github.com/ESGF/esgf.github.io/wiki/)         */
    [  30](https://github.com/ESGF/esgf.github.io/wiki/)         "facets": {
    [  31](https://github.com/ESGF/esgf.github.io/wiki/)             "activity": "<activity/project>",
    [  32](https://github.com/ESGF/esgf.github.io/wiki/)             "product": "<product>",
    [  33](https://github.com/ESGF/esgf.github.io/wiki/)             "institute": "<institute>",
    [  34](https://github.com/ESGF/esgf.github.io/wiki/)             "model": "<model>",
    [  35](https://github.com/ESGF/esgf.github.io/wiki/)             // ... more DRS facets here
    [  36](https://github.com/ESGF/esgf.github.io/wiki/)         },
    [  37](https://github.com/ESGF/esgf.github.io/wiki/)         "files": {
    [  38](https://github.com/ESGF/esgf.github.io/wiki/)             // filepaths are relative to a dataset directory.  For CMIP5 this would be "<variable>/<filename>.nc"
    [  39](https://github.com/ESGF/esgf.github.io/wiki/)             // Future checksum_types could contain more structure.  E.g. separate hashes
    [  40](https://github.com/ESGF/esgf.github.io/wiki/)             // for data and metadata or a merkle tree.
    [  41](https://github.com/ESGF/esgf.github.io/wiki/)             "<filepath>": {"checksum": "<checksum>", "checksum_type": "<type>", "size": <size-in-bytes>},
    [  42](https://github.com/ESGF/esgf.github.io/wiki/)             "<filepath>": {"checksum": "<checksum>", "checksum_type": "<type>", "size": <size-in-bytes>},
    [  43](https://github.com/ESGF/esgf.github.io/wiki/)             "<filepath>": {"checksum": "<checksum>", "checksum_type": "<type>", "size": <size-in-bytes>},
    [  44](https://github.com/ESGF/esgf.github.io/wiki/)             // ...
    [  45](https://github.com/ESGF/esgf.github.io/wiki/)         }  
    [  46](https://github.com/ESGF/esgf.github.io/wiki/)     }
    [  47](https://github.com/ESGF/esgf.github.io/wiki/) }
    

###  Document Example

For instance an example document would be

    
    
    [   1](https://github.com/ESGF/esgf.github.io/wiki/) {
    [   2](https://github.com/ESGF/esgf.github.io/wiki/)     "header": {
    [   3](https://github.com/ESGF/esgf.github.io/wiki/)         "id": "cmip5.EXAMPLE.output1.MOHC.HadCM3.1pctto4x.mon.ocean.Omon.r1i1p1.v20120320",
    [   4](https://github.com/ESGF/esgf.github.io/wiki/)         "catalog_version": "0.0.1",
    [   5](https://github.com/ESGF/esgf.github.io/wiki/)         "body_hash": "6127d07cbbb4464ace675b21835da3c5070e592b",
    [   6](https://github.com/ESGF/esgf.github.io/wiki/)         "body_hash_type": "SHA1",
    [   7](https://github.com/ESGF/esgf.github.io/wiki/)         "created": "2012-03-20 13:03:11+00:00",
    [   8](https://github.com/ESGF/esgf.github.io/wiki/)         "properties": {
    [   9](https://github.com/ESGF/esgf.github.io/wiki/)             "title": "An example ESGF catalog document",
    [  10](https://github.com/ESGF/esgf.github.io/wiki/)         },
    [  11](https://github.com/ESGF/esgf.github.io/wiki/)         "links": {
    [  12](https://github.com/ESGF/esgf.github.io/wiki/)             'thredds': 'http://cmip-dn.badc.rl.ac.uk/thredds/EXAMPLE/catalog.xml',
    [  13](https://github.com/ESGF/esgf.github.io/wiki/)         }
    [  14](https://github.com/ESGF/esgf.github.io/wiki/)     },
    [  15](https://github.com/ESGF/esgf.github.io/wiki/)     "body": {
    [  16](https://github.com/ESGF/esgf.github.io/wiki/)         "dataset_id": "cmip5.EXAMPLE.output1.MOHC.HadCM3.1pctto4x.mon.ocean.Omon.r1i1p1",
    [  17](https://github.com/ESGF/esgf.github.io/wiki/)         "version": "20120320",
    [  18](https://github.com/ESGF/esgf.github.io/wiki/)         "facets": {
    [  19](https://github.com/ESGF/esgf.github.io/wiki/)             "activity": "cmip5",
    [  20](https://github.com/ESGF/esgf.github.io/wiki/)             "product": "EXAMPLE",
    [  21](https://github.com/ESGF/esgf.github.io/wiki/)             "institute": "MOHC",
    [  22](https://github.com/ESGF/esgf.github.io/wiki/)             "model": "HadCM3",
    [  23](https://github.com/ESGF/esgf.github.io/wiki/)             "experiment": "1pctto4x",
    [  24](https://github.com/ESGF/esgf.github.io/wiki/)             "frequency": "mon",
    [  25](https://github.com/ESGF/esgf.github.io/wiki/)             "realm": "ocean",
    [  26](https://github.com/ESGF/esgf.github.io/wiki/)             "mip_table": "Omon",
    [  27](https://github.com/ESGF/esgf.github.io/wiki/)             "ensemble": "r1i1p1"
    [  28](https://github.com/ESGF/esgf.github.io/wiki/)         },
    [  29](https://github.com/ESGF/esgf.github.io/wiki/)         "files": {
    [  30](https://github.com/ESGF/esgf.github.io/wiki/)             "thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2001123114-2004010104.nc": {
    [  31](https://github.com/ESGF/esgf.github.io/wiki/)                 "checksum": "5933f07ad44047c3e7b10451af2e5d55", "checksum_type": "MD5", "size": 42
    [  32](https://github.com/ESGF/esgf.github.io/wiki/)             },
    [  33](https://github.com/ESGF/esgf.github.io/wiki/)             "thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2005123119-2008010109.nc": {
    [  34](https://github.com/ESGF/esgf.github.io/wiki/)                 "checksum": "351573a8493903964ad65a6d0e35e6a4", "checksum_type": "MD5", "size": 42
    [  35](https://github.com/ESGF/esgf.github.io/wiki/)             },
    [  36](https://github.com/ESGF/esgf.github.io/wiki/)             "thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2008010109-2010010100.nc": {
    [  37](https://github.com/ESGF/esgf.github.io/wiki/)                 "checksum": "98488b3a621096ec1f3dcdfdd04c5973", "checksum_type": "MD5", "size": 42
    [  38](https://github.com/ESGF/esgf.github.io/wiki/)             },
    [  39](https://github.com/ESGF/esgf.github.io/wiki/)             "thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2004010104-2005123119.nc": {
    [  40](https://github.com/ESGF/esgf.github.io/wiki/)                 "checksum": "71aeefe23ebd08ef76733f8eea280728", "checksum_type": "MD5", "size": 42
    [  41](https://github.com/ESGF/esgf.github.io/wiki/)             },
    [  42](https://github.com/ESGF/esgf.github.io/wiki/)             "thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2000010100-2001123114.nc": {
    [  43](https://github.com/ESGF/esgf.github.io/wiki/)                 "checksum": "09dfd9d793f9edcbb8348f029214bba0", "checksum_type": "MD5", "size": 42
    [  44](https://github.com/ESGF/esgf.github.io/wiki/)             },
    [  45](https://github.com/ESGF/esgf.github.io/wiki/)         }
    [  46](https://github.com/ESGF/esgf.github.io/wiki/)     }
    [  47](https://github.com/ESGF/esgf.github.io/wiki/) }
    

For generating the body-hash you would encode the body into the  following
byte-stream (line-breaks included for readability only):

    
    
    {"dataset_id":"cmip5.EXAMPLE.output1.MOHC.HadCM3.1pctto4x.mon.ocean.Omon.r1i1p
    1","facets":{"activity":"cmip5","ensemble":"r1i1p1","experiment":"1pctto4x","f
    requency":"mon","institute":"MOHC","mip_table":"Omon","model":"HadCM3","produc
    t":"EXAMPLE","realm":"ocean"},"files":{"thetao/thetao_Omon_HadCM3_1pctto4x_r1i
    1p1_2000010100-2001123114.nc":{"checksum":"09dfd9d793f9edcbb8348f029214bba0","
    checksum_type":"MD5","size":42},"thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_200
    1123114-2004010104.nc":{"checksum":"5933f07ad44047c3e7b10451af2e5d55","checksu
    m_type":"MD5","size":42},"thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2004010104
    -2005123119.nc":{"checksum":"71aeefe23ebd08ef76733f8eea280728","checksum_type"
    :"MD5","size":42},"thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2005123119-200801
    0109.nc":{"checksum":"351573a8493903964ad65a6d0e35e6a4","checksum_type":"MD5",
    "size":42},"thetao/thetao_Omon_HadCM3_1pctto4x_r1i1p1_2008010109-2010010100.nc
    ":{"checksum":"98488b3a621096ec1f3dcdfdd04c5973","checksum_type":"MD5","size":
    42}},"version":"20120320"}

which has a sha1-hash of

    
    
    $ sha1hash example.json
    6127d07cbbb4464ace675b21835da3c5070e592b  example.json

** TODO ** : why no tracking_id? 

##  Tools Required

We will need a toolkit that can do these things:

  1. validate a catalog (check body_hash is valid) 
  2. THREDDS XML --> catalog (from URL or filesystem) 

  3. esgpublish mapfile --> catalog 

  4. esgpublish database --> catalog 

  5. Compare catalog to filesystem (list file checksum misses, missing files) 

