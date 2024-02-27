[melibraries.ca](https://melibraries.ca) is the user-facing website that is used by users of most Albertas libraries to log in and register themselves with other libraries so that their account will be able to use resources at the other library systems.

In 2024, the webserver hosting this website was upgraded to an Ubuntu 22.04 webserver running Apache and PHP 8.1 called `epl-me-prd.epl.ca`.

Additionally, there is a development webserver called `epl-me-dev.epl.ca` that can be used for testing and development. Each server also hosts the `melibraries` MySQL database (it's called `melibraries-dev` on the development server, to avoid confusion when working on them).

The on `epl-me-prd`, the website project is located in the `/var/www/melibraries.ca` folder, and the webroot is the `public/` folder within the project.

Here is the working Apache2 configuration for the website, located in the `/etc/apache2/sites-available/melibraries.ca.conf` file.
```
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerName melibraries.ca
        ServerAlias www.melibraries.ca
        ServerAdmin sharegh.yusefi@epl.ca
        DocumentRoot /var/www/melibraries.ca/public

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        SSLCertificateFile    /etc/ssl/certs/melibraries2023.crt
        SSLCertificateKeyFile /etc/ssl/private/melibraries2023.key
        SSLCertificateChainFile /etc/ssl/certs/DigiCertCA.crt

        RewriteEngine on
        RewriteCond %{HTTP_HOST} ^www\.melibraries\.ca$
        RewriteRule ^ https://melibraries.ca%{REQUEST_URI} [L,R=301]
</VirtualHost>
</IfModule>

<VirtualHost *:80>
  ServerName melibraries.ca
  ServerAlias www.melibraries.ca
  ServerAdmin sharegh.yusefi@epl.ca
  DocumentRoot /var/www/melibraries.ca/public

  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined

  RewriteEngine on
  RewriteCond %{SERVER_NAME} =melibraries.ca [OR]
  RewriteCond %{SERVER_NAME} =www.melibraries.ca
  RewriteRule ^ https://melibraries.ca%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```


## MeLibraries.ca 2024 Server Upgrade Post Mortem:

- The MeLibraries service worked fine for a day, but later, several libraries started returning a CONFIG_ERROR after sending them requests.

- The problem was due to a missing CA cert in the certificate chain in the webserver configuration. While web browsers continued to work just fine with the original certificate configuration, backend services using CURL were silently failing due to a missing CA certificate in the chain.

- Initial testing after cutover looked fine, but the first failures happened a day (or so) later because the certificates from the old server remained cached, and it wasn't until the cache expired that things began to fail.

- The specific problem related to the servers at St. Albert not being able to retrieve the https://melibraries.ca/city_codes_ab/citycodes.xml file and update it (using curl or the like) on the backend. With this file out of date, and with a certificate failure, it wasn't running properly.

- Although the service would process requests successfully, theyd' return "CONFIG_ERROR", which the melibraries.ca site interpreted as a failure, and wouldn't log the update/registration, and would not send the email about a new PIN being set for the remote library.

### Lesson Learned
For consistent SSL/TLS functionality across all clients, including automated scripts and browsers, it's crucial to ensure your server is configured to provide the complete certificate chain (all intermediate certificates leading up to but not including the root CA certificate). This configuration allows clients that don't automatically fetch missing intermediates, like curl, to successfully validate the certificate chain.

The DigiCertCA.crt file can be concatenated into the melibraries.crt file so that the extra 
SSLCertificateChainFile /etc/ssl/certs/DigiCertCA.crt
is not required. (Although the latter, older method is what we used for now to get things working.)