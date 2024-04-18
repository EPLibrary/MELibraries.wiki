

# Need to look up a place name or code? 
Trevor Tye (SAPL) has built a tool to help staff look up codes and place names should you have to register a user by hand. [Community Code Search](https://drive.google.com/file/d/0B8ASNAh3hmfzQU5Bc1dWSGdjcjA/view?resourcekey=0-nQB-ET5NihAZQtxPpvwaUQ)
# City code lookups 
The ME servers installed at each site have a local copy of the regional place names for the entire area that the federation covers, for ME libraries that's all of Alberta. There is a configuration file called [region_config.properties](Configuration-and-Property-Files#region_configproperties) that contains entries for the URL to a canonical list that is referenced to create a local [region_config.properties](Configuration-and-Property-Files#region_configproperties) file in your configuration directory. If there has been an update to the list of city codes, just delete or rename the [region.properties](Configuration-and-Property-Files#regionproperties) file, and the server will go and get a fresh one. The only exception to this rule is if the [region_config.properties](Configuration-and-Property-Files#region_configproperties)' `"refresh"` entry is set to "never".



Source:  
Municipal Services Branch  
17th Floor Commerce Place   
10155 - 102 Street Edmonton, Alberta T5J 4L4    
Phone: 780-427-2225 Fax: 780-420-1016   
E-mail: lgs.update@gov.ab.ca   
XML File [citycodes.xml](https://melibraries.ca/city_codes_ab/citycodes.xml)

Updated April 18, 2024   
