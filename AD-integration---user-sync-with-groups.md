### **Installationsguide til SimpelSAML II og SSO i OS2Dagsorden.**

### **Installationskrav**
* En webserver som kan køre PHP scripts.
* PHP version nyere end 5.3.0.

* Understøttelse af følgende PHP udvidelser:
    * Påkrævet: date, dom, hash, libxml, openssl, pcre, SPL, zlib, json
    * Hvis der bruges kryptering eller digitale signaturer: mcrypt
    * Ved brug af LDAP: ldap
    * Hvis der skal gemmes sessionsdata: memcache
    * Ved brug af databaser:
         * Påkrævet: PDO
         * Database driver: (mysql, pgsql, ...)

Alt efter hvilken installation der arbejdes med kan der forekomme variationer i de faktiske udvidelser på serveren.

### **Installation af SimpleSAML**

Den seneste version kan altid hentes her: https://simplesamlphp.org/download.

Skift til det bibliotek, hvori filen er blevet hentet til og pak denne ud ved hjælp af nedenstående kommandoer. 
1. cd /var
2. tar xzf simplesamlphp-1.x.y.tar.gz
3. mv simplesamlphp-1.x.y simplesamlphp
4. mv simplesamlphp /var/www/<domain>/simplesamlphp


### **Oprettelse af certifikat**

Kør følgende som root på serveren:

openssl req -x509 -nodes -sha256 -days 3650 -newkey rsa:2048 -keyout saml.key -out saml.pem

Her angives også brugen af letsencrypt. AD-FS plejer ikke at være fan af selv signerede certificater. Da der kommer en accept prompt. 

Certifikaterne skal ligge på servere i følgende stier og indsat i saml20-sp-remote.php:

/var/www/<domain>/simplesamlphp/metadata/saml20-sp-remote.php

/var/www/<domain>/simplesamlphp/cert/saml.crt

/var/www/<domain>/simplesamlphp/cert/saml.pem

### **Konfiguration af Apache2**


<VirtualHost *>
        ServerName <domain>
        DocumentRoot /var/www/<domain>/public_html

        Alias /simplesaml /var/www/<domain>/simplesamlphp

        <Directory /var/www/<domain>/simplesamlphp>
            <IfModule !mod_authz_core.c>
            # For Apache 2.2:
            Order allow,deny
            Allow from all
            </IfModule>
            <IfModule mod_authz_core.c>
            # For Apache 2.4:
            Require all granted
            </IfModule>
        </Directory>
</VirtualHost>

### **Konfiguration af config.php**

1. Definer et administrator password.
'auth.adminpassword' => 'NYT PASSWORD HER',
2. Generer en tilfældig streng af tal og bogstaver ved at bruge følgende kommando
tr -c -d '0123456789abcdefghijklmnopqrstuvwxyz' </dev/urandom | dd bs=32 count=1 2>/dev/null;echo
3. Indsæt den genererede streng i følgende linje i config.php:
'secretsalt' => '<INDSÆT STRENG HER>’,
4. Opdater nedenstående oplysninger så de er korrekte for din organisation:
'technicalcontact_name'     => 'NAVN HER',
'technicalcontact_email'    => 'EMAIL HER',
 
'language.default'      => 'da',
'timezone' => 'Europe/Copenhagen',


### **Test og informationside til SimpleSAML**

Efter installation af SimpleSAML kan du bruge følgende side til at teste services og se mere infomation omkring din installation:
https://<domain>/simplesaml/


 
Indsamling af diverse oplysninger
AD Mapning
 
Server installation
Apache2
/var/www/<domain>/simplesamlphp ← Installation mappe til Simplesamlphp.
/var/www/<domain>/public_html ← Drupal installation

## SSO configuration in Drupal
Need to be enabled follows modules
* simpleSAMLphp Authentication
* Os2dagsorden simpleSAMLphp

simpleSAMLphp needs to be running on the server and have SSL enabled.

### Configuration
Open  **/admin/config/people/simplesamlphp_auth**
### Basic configuration
Check **Activate authentication via SimpleSAMLphp** option.
Check **Force https for login links** option. Make sure your server has SSL certificate.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/Basic_settings.JPG)
### User info and syncing
Then we plugged in the attribute data from the claims to map into the Drupal user attributes.
![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/user_settings.JPG)
### Drupal Authentication
Check  **Allow authentication with local Drupal account**s option if f you want to let people log in with local Drupal accounts (without using simpleSAMLphp). If you want to restrict this privilege to  user roles you can select needed roles in field below
![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/drupal_auth.JPG)
### User Provisioning
“Register users” and “Enable authentication for manually created users” checkboxes need to be set, if Drupal account should be automatically created for users that authenticate using SimpleSAMLphp and manually created users can use  SimpleSAMLphp for authentication 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/user_provisioning.JPG)
## LDAP configuration in Drupal
Need to be enabled follows modules
* LDAP Authentication
* LDAP Authorization 
* LDAP Authorization  Drupal Roles
* LDAP Profile
* LDAP SSO
* LDAP Servers
* OS2Dagsorden AD Integration

### Configuration
Proceed to Administer -> Site Configuration -> LDAP Configuration (/admin/config/people/ldap/)

### LDAP Servers
Start by selecting _**Add LDAP Server Configuration**_

**Connection Settings** - set up LDAP server attributes, such as Server name, server type, LDAP server IP and port.

**Binding Method** - "Anonymous Bind" should be selected

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_servers_binding%20method.JPG)

Within **Base DNs for LDAP users, groups, and other entries** set up  the common high-level DN for get all of the groups and their users. Next have to define some basic attributes, the AuthName attribute that hold username and the Email attribute that hold mail.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_servers_users.JPG)

**Ldap pagination** – define max number of entries returned at a time by your ldap server. 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_server_pagination.JPG)

### LDAP Authentication Settings
Be sure that “**Mixed Mode**”  is selected in the **Allowable Authentications** 

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_servers_binding%20method.JPG)

In **"Drupal User Account Creation"** section select **"Associate Drupal account with the LDAP entry..."**, in "**Existing Drupal User Account Conflict**" group and “C**reate accounts automatically for ldap authenticated users…**”  In "**Account Creation for LDAP Authenticated Users**" group

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_auth_user_create.JPG)

For the entire **Email section** select follows options

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_auth_email.JPG)

### LDAP to drupal role Configuration

Main goal of these settings to map of LDAP user to drupal role 

Use strategy II and define DN string attribute that you want to use for role mapping

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_auth_role.JPG)

Map “raw authorization ids" to drupal roles using follows syntax raw authorization ids|drupal_role

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_auth_role_mapping.JPG)
### User sync settings
Define base DNs for users search. Each DNs start in new line. Each Base DN will be queried and results merged

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_query_base_DN.JPG)

Define base DNs for inactive users

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_query_inactive_users.JPG)

Define LDAP query filter and attributes that will be returned

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20SSO%20and%20ADFS/LDAP_query_attr.JPG)