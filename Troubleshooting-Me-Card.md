This document contains information that will help your institution diagnose common issues related to circulation and the Me Card.

# The server says there is a problem with the customer’s postal code but it looks Ok to me?
Look at the customer’s code and see if there are any mistaken or transposed characters. The character 0 (zero) looks like an uppercase ‘O’ to a human, but to the metro server they are different.

# How can I test procrun?
`prunmgr.exe` is a GUI application for helping to set up command line options for your startup script. The way to use it on an installed service is:
```bash
c:\metro\prunmgr.exe //ES//Metro
```

# I see `*.fail` file(s) in the logs directory, what’s going on?
The metro server has received a legitimate customer creation or update request but the ILS failed to load the user, which can occur for different reasons on different ILSes.

Generally this can occur if the ILS is unreachable by the communication protocol set in the `environment.properties` file. For example if `update-protocol` is set to `polaris-api` and the web service is down for maintenance, or the sub net is unreachable, the `update` request will timeout and a `{USER_ID}.fail` file is created. These files contain all the information needed to create a customer, so staff should do so manually. If there are a lot of fail files, [there are scripts to help automate the process](https://github.com/EPLibrary/MELibraries/wiki/ILS-preparation-for-Me-Card#user-content-Additional_scripts) in the `$METRO_HOME/logs/Customers` directory.

For Horizon users `fail` files usually mean that the customer’s city doesn't have a code listed in the `city_st.properties` file. Create a city code nemonic in the ILS then add it to your `city_st.properties` file. Next, find the customer’s timestamped bimport file and reload the customer’s account with bimport manually. Alternatively you can cut and paste the customer data into a file named `metro-[user_id]-bimport.txt`, where the number in the middle is the customer’s user id. The next time the scheduled loader runs it will reload it.

For Unix users this usually means that there is a spelling mistake in the symphony.properties file.
The fastest way to deal with this is to copy over the user’s information to the ILS and user `$METRO_HOME/logs/Customers/loadflatuser.sh` to create or update the account.  [See here for a script that will create the user from a given flat user file on the command line](https://github.com/EPLibrary/MELibraries/wiki/ILS-preparation-for-Me-Card#user-content-Additional_scripts).

# What to do with members who are unsuccessful at using the web service?
Verify that the customer is not *barred* or [restricted in some other way](https://github.com/EPLibrary/MELibraries/wiki/Membership-Requirements). If they are, work to resolve the situation appropriately (ie. by taking payment to bring any fees owing below limit, or unbar the card after verifying ID if the card was mailed home).
Ensure that the customer has an email address on file. If not, add an email address to their account and try registering through melibraries.ca again.
If the registration is still unsuccessful, let the customer know that they can still register manually in person at any of the other member libraries. Each other library would need to call your institution to verify the status of the customer, as per the normal reciprocal borrower procedures.
If symptoms persist contact product support (See getting help).

# We have had several ME online registrations fail due to unknown city codes. What's going on?
There are two times this may be an issue.
1) The customer's address includes a city, town, or hamlet name that is not recognized as an official place name. 
    1) The fix is either change or correct their address to use a valid Alberta place name to a valid place name.
    2) Request the Alberta place name be added to the [canonical list of place names](https://melibraries.ca/city_codes_ab/citycodes.xml). You can do this by contacting andrew.nisbet (@) epl.ca.
2) The Horizon ILS does not have a nemonic code for the city saved in the `city_st.properties` file. Once a code is entered into your `city_st.properties` file, the customer can then be reloaded.
