**Required** used to config which type of ILS will be used by the Metro server.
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