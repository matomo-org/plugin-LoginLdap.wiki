To enable Kerberos in Piwik:

*     Check that you can login with LDAP and parameters are correct
*     Set enable Kerberos parameter in admin section to "true"
*     Or in config.ini.php LoginLdap section set **useKerberos = "true"**
*     Enable Kerberos in you Apache/IIS/nginx webserver (for example: [http://modauthkerb.sourceforge.net/configure.html](http://modauthkerb.sourceforge.net/configure.html))
*     Or set Apache env parameter manually to test: **"SetEnv REMOTE_USER user"** (in .htaccess file or httpd.conf) 