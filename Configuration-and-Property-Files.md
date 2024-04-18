Each file must include key value pairs in the example, and the name of the field must be spelled correctly. There are templates for these files in the **example ** sections. 

# environment.properties 
 
Contains key information like API key of the authorized website, user name etc.
The library code is an UPPER case 3-character code for your library which will be assigned to you. MeCardPolicy.java uses a factory method to determine how to compute customer eligibility. If this is not set correctly you will either get anUnsupportedLibraryException if there is not LIBPolicy.java file that extends MeCardPolicy.java, or your customer will get a message saying there is a problem with their account, please contact your home library. This occurs because you might be testing the customer from St. Albert against EPL policies.
The API key should never be changed unless all the valid participating libraries agree to change it. This key is sent by a valid web site (melibraries.ca) to prove they are a legitimate consumer of customer information.
The date format setting is only used by BImport to correctly format ANSI dates to the system set date format. The field is mandatory.
The following are currently available protocol types:
1) symphony-api 
2) sip2
3) bimport
4) dummy
5) polaris-api
6) polaris-sql

=== Example ===
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <comment>
        Library settings.
    </comment>
    <entry key="library-code">Library 4-character ID (like WBRL)</entry>
    <entry key="api-key">some_secret_API_key</entry>
    <entry key="debug">true</entry>
    <entry key="status-protocol">sip2</entry>
    <entry key="get-protocol">sip2</entry>
    <entry key="exists-protocol">sip2</entry>
    <entry key="update-protocol">polaris-api</entry>
    <entry key="create-protocol">polaris-api</entry>
    <entry key="user-name">sirsi</entry>
    <entry key="password">[unset password]</entry>
    <entry key="date-format">yyyy-MM-dd</entry> <!-- yyyy-MM-dd'T'HH:mm:ss -->
    <entry key="metro-port">2004</entry>
    <entry key="non-resident-types">ill, inter, mnra, mnrsen, mrecip, nra, nrj, nrsen, nrya, RecipJ, RecipYA, tal</entry>
    <entry key="reciprocal-types">recip</entry>
    <entry key="juvenile-types">nrj, nrya, rj, rya, metroYA, metroJ, RecipJ, RecipYA</entry>
    <entry key="fail-goodstanding-sentinel">barred</entry>
    <entry key="lost-card-sentinel">LOSTCARD</entry>
    <entry key="ils-type">POLARIS</entry>
    <entry key="password-max-length">10</entry>
    <entry key="password-min-length">3</entry>
    <entry key="allowed-password-characters">thias eloH12345678</entry>
</properties>
```

== bimport.properties ==

Horizon users only, provides configuration information used to create the bat, header and data files used with BImport.

=== Example ===
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
	<comment>
		BImport settings for Horizon installations.
	</comment>
	<entry key="load-dir">c:\metrosapl\logs\Customers</entry>
	<entry key="bimport-dir">c:\metrosapl\bimport</entry>
	<entry key="server-alias">'Horizon MSSQL Server'</entry>
	<entry key="password">sql54200</entry>
	<entry key="user">sa</entry>
	<entry key="database">stalbert</entry>
	<entry key="borrower-key">second_id</entry>
	<entry key="version">m41</entry>
	<entry key="btype">metro</entry>
	<entry key="mail-type">dom</entry>
	<entry key="location">st</entry>
	<entry key="indexed">true</entry>
	<entry key="send-preoverdue">true</entry>
</properties>
```

== symphony.properties ==
 
Symphony users only, contains information applied by default when creating a user, like their profile. There is one unchecked value for ssh which takes a value of <user_name>@<server_name>. Alternatively, some sites that have connection issues, or ssh key issues can use the more flexible and more verbose load script called <code>loaduser.sh</code>. This file can be found in the <code>$ME_HOME/unix</code> directory (contact anisbet@epl.ca if you would like to pursue this option.

This script still uses ssh to execute commands on the ILS, however, it can negotiate entering a password if the ILS admin can't or won't add the ME server's public key to sirsi user's <code>.ssh/autherized_keys</code>. It can also pass additional variables to the server if the SD binaries can't '''find their linked libraries'''.

To use this option replace the server <code><entry key="ssh">[user_name]@[server_name]</entry></code> with <code>DEFER:/path/to/loaduser.sh</code> in the Symphony.properties file. Typically this file can reside in the <code>$ME_HOME/logs/Customers</code> directory. This way if you want to reload a customer on the ILS you can go to a command prompt on the ME server and type the following.
<pre>
$ cd metro/logs/Customers
$ ./loaduser.sh 21221012345678.flat UPDATE # or CREATE if that's what you're trying to do.
</pre>

[[loaduser log contents | The loaduser.sh writes it contents to loaduser.log, whose contents look something like this]].
=== Example ===
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">
<properties>
    <comment>Default creation policies for loadflatuser on Symphony (ssh tag optional)</comment>
    <entry key="load-dir">.</entry>
    <entry key="ssh">[user]@[someserver.com]</entry>
    <entry key="USER_LIBRARY">EPLMNA</entry>
    <entry key="USER_PROFILE">EPL-METRO</entry>
    <entry key="USER_PREF_LANG">ENGLISH</entry>
    <entry key="USER_STATUS">OK</entry>
    <entry key="USER_ROUTING_FLAG">Y</entry>
    <entry key="USER_CHG_HIST_RULE">ALLCHARGES</entry>
    <entry key="USER_ACCESS">PUBLIC</entry>
    <entry key="USER_ENVIRONMENT">PUBLIC</entry>
    <entry key="USER_CATEGORY2">ADULT</entry>
</properties>
```

== debug.properties ==

contains canned results for testing the service. The results are JSON formatted. This file is helpful if you need to trouble shoot connectivity to the metro server. It is also an excellent way to respond to requests during an ILS outage -- either planned or unplanned.

== [[sip.properties]] ==
 
Provides SIP settings used when querying server status and user accounts. Please ensure your SIP2 license is installed and the server is operational. It is recommended that you have a dedicated port for metro. See your ILS vendor for details. Symphony users under Unix can take advantage of additional functionality by adjusting their SIP2 configuration for metro.

== [[message.properties]] ==
 
Provides users with feed back to the melibraries.ca website in the voice of your institution.

== [[polaris.properties]] ==
''' OBSOLETE ''' use papi.properties instead.
'''*** Warning *** these settings are likely to change as development progresses. Check back here regularly for updates.'''
The institutions that are using Polaris as an ILS will need to have their REST settings set in this file.
== [[polaris_sql.properties]] ==
The institutions that are using Polaris SQL for ILS transactions need to have connection and default customer creation settings set in this file.

== [[papi.properties]] ==
The institutions that are using Polaris API (PAPI) will need to have their REST settings set in this file.

= '''Unchecked config files''' =
 
may or may not exist in the config directory, and the stored values are not validated nor are the names of the values checked. An example of an unchecked config file is sysvar.properties.
== [[sysvar.properties]] ==
Unchecked config that contains special variables that may not be set depending on the permissions of the user that installed or started the Metro Server. The file can include things like PATH, or UPATH for Symphony users.

== [[city_st.properties]] ==
Horizon users only, provides site specific city codes used when creating users.

== [[region_config.properties]] ==
This file tells the ME server where to get the canonical list of place names. Every time the ME server is restarted the canonical list is referenced and a local copy is cached in your configuration directory. You can stop the server from replacing the cached copy ('''but why would you?''') by setting the '''refresh''' entry to '''never''' (but you won't do that will you?).