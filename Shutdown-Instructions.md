During the US Government shutdown, the following actions should be taken by **all** Data Node administrators:

1. Use the BADC Attribute Service for CMIP5 access control (instead of the usual PCMDI Attribute Service).

Edit the file /esg/config/esgf_ats_static.xml. Remove all current references to CMIP5 endpoints, and replace them with the following endpoints:

<attribute type="CMIP5 Research"
            attributeService="https://esgf-index1.ceda.ac.uk/esgf-idp/saml/soap/secure/attributeService.htm"
            description="Users of CMIP5 data for non-commercial research purposes only"
            registrationService="https://esgf-index1.ceda.ac.uk/esgf-idp/secure/registrationService.htm"/>
<attribute type="CMIP5 Commercial"
            attributeService="https://esgf-index1.ceda.ac.uk/esgf-idp/saml/soap/secure/attributeService.htm"
            description="Users of CMIP5 data for commercial purposes"
            registrationService="https://esgf-index1.ceda.ac.uk/esgf-idp/secure/registrationService.htm"/>

Hi