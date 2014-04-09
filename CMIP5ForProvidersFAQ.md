
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **MOVE**. |
| The content of this page will be revised and moved to one or more other pages in the new wiki structure. |


#  FAQ for data providers

This page provides some answers to questions asked by data providers. If you
want to find answers given by data providers to to questions about their data
then use [CMIP5ProviderFAQ](https://github.com/ESGF/esgf.github.io/wiki/CMIP5ProviderFAQ) .

How do I provide data that is not in the MIP tables or Requested Variables
list?

    
(Answer status: draft)      
You can provide data not requested by CMIP5, though this data will have limited support by the CMIP5 infrastructure. Here is some guidance on how to handle this non-requested data: 

  1. Write the data through CMOR (or equivalent). If you elect not to use CMOR then please make the data CF compliant (use [ http://titania.badc.rl.ac.uk/cgi-bin/cf-checker.pl ](http://titania.badc.rl.ac.uk/cgi-bin/cf-checker.pl) to check the data). If you variable does not have a CF standard name consider adding it through the CF mailing list. 

  2. The CMOR/DRS 'product' should be 'unsolicited' (not 'output'). 
  3. The unsolicited variable names should not be the same as any of the requested CMIP5 variable names. Possible exceptions are when one might want to provide output of one of the CMIP5 variables, but at a different frequency, or on a different set of levels to those requests (e.g. model levels rather than pressure levels). In this case the variable name should be the same as the requested variable. 
  4. You can maintain a set of local MIP tables for use by CMOR. Use the latest versions of the MIP tables as a template. 
  5. Choose a suitable name for the CMOR/MIP table. Where variables are based on those requested put them in an equivalent table suffixed with 'Extras' e.g. ' AmonExtras ' 

  6. Publish using the DRS identifiers as you do for other data, including a version. 
  7. If you find exceptions not covered by these recommendations, or see problems with them mail the cmor (cmor AT lists.llnl.gov) or goessp (go-essp-tech AT ucar.edu) mailing lists. 

