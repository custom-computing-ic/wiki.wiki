# User Management 

This page describes how to manage user accounts for the AxelCluster.

This page is for admins. Feel free to read about, but you probably won't have permissions to run most of the commands.

We have around 13 machines all running Linux (CentOS 5/6). All machines are located in the server room where we have no physical access. These system are all networked to a single switch configured with a single subnet. All IP (v4) address are real IP address obtained from a DHCP server which is not controlled by us. There is also an NFS server, again, not controlled by us, hosting the files of all users. Since physical access is not allowed, all access to the cluster resources are through SSH.

Current configuration:

 1. LDAP server: CentOS 6.3 (cccad1.doc.ic.ac.uk)
 1. LDAP client: CentOS 5.5 or CentOS 6.3
 1. Domain name: *.doc.ic.ac.uk

## Preparation
We need to generate the certification and key for the SSL/TLS connection. We use "dummy" as the pass phrase when asked. It will be removed after the second command.

```
# cd /etc/pki/tls/certs

# make server.key
umask 77 ; \
/usr/bin/openssl genrsa -aes128 2048 > server.key
Generating RSA private key, 2048 bit long modulus
.........................................................................+++
.+++
e is 65537 (0x10001)
Enter pass phrase:dummy
Verifying - Enter pass phrase:dummy

# openssl rsa -in server.key -out server.key
Enter pass phrase for server.key:
writing RSA key

# make server.csr
umask 77 ; \
/usr/bin/openssl req -utf8 -new -key server.key -out server.csr
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a
DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:GB
State or Province Name (full name) []:London
Locality Name (eg, city) [Default City]:London
Organization Name (eg, company) [Default Company Ltd]:Imperial College London
Organizational Unit Name (eg, section) []:Custom Computing
Common Name (eg, your name or your server's hostname) []:cccad1.doc.ic.ac.uk
Email Address []:root@cccad1.doc.ic.ac.uk

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:<-- do not input anything here, just press enter
An optional company name []:<-- do not input anything here, just press enter

# openssl x509 -in server.csr -out server.crt -req -signkey server.key -days 3650
Signature ok
subject=/C=GB/ST=London/L=London/O=Imperial College London/OU=Custom Computing/C
N=cccad1.doc.ic.ac.uk/emailAddress=root@cccad1.doc.ic.ac.uk
Getting Private key
# chmod 400 server.*
```

## Server Setup

### Step 1: Installation
First, install the LDAP server and client packages.

```
yum -y install openldap-clients openldap-servers nss-pam-ldapd
yum -y remove sssd
```

### Step 2: Configuration
Create or overwrite the /etc/sysconfig/ldap file as:

```
# /etc/sysconfig/ldap
SLAPD_LDAP=yes
SLAPD_LDAPI=yes
SLAPD_LDAPS=no
```

Create or overwrite the /etc/openldap/slapd.conf file as:

```
pidfile     /var/run/openldap/slapd.pid
argsfile    /var/run/openldap/slapd.args
```
Remove the old contents in the /etc/openldap/slapd.d/ directory. And then test the configuration files.

```
# rm -rf /etc/openldap/slapd.d/*
# slaptest -f /etc/openldap/slapd.conf -F /etc/openldap/slapd.d
config file testing succeeded
```
Modify line 4 of /etc/openldap/slapd.d/cn=config/olcDatabase\={0}config.ldif to be:

```
olcAccess: {0}to * by dn.exact=gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth manage by * break
```
Create or overwrite the /etc/openldap/slapd.d/cn=config/olcDatabase\={1}monitor.ldif file as:

```
dn: olcDatabase={1}monitor
objectClass: olcDatabaseConfig
olcDatabase: {1}monitor
olcAccess: {1}to * by dn.exact=gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth manage by * break
olcAddContentAcl: FALSE
olcLastMod: TRUE
olcMaxDerefDepth: 15
olcReadOnly: FALSE
olcMonitoring: FALSE
structuralObjectClass: olcDatabaseConfig
creatorsName: cn=config
modifiersName: cn=config
```
Set the correct permissions and start the 'slapd' daemon.

```
# chown -R ldap. /etc/openldap/slapd.d
# chmod -R 700 /etc/openldap/slapd.d
# service slapd start
Starting slapd:                                            [  OK  ]
# chkconfig slapd on
```
### Step 3: Initialisation
Initialising the LDAP database.

```
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/core.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/cosine.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/nis.ldif
# ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/inetorgperson.ldif
```
Generate a password for administrating the OpenLDAP server. Important: user a secure administrator password and remember it!

```
# slappasswd
New password:your_LDAP_admin_password
Re-enter new password:your_LDAP_admin_password
{SSHA}JB4OE4FtKdzd9hlxIrZQhfPct2I+Xbg1<-- remember this string (copy)
```
Initialise the back-end by:

```
# ldapadd -Y EXTERNAL -H ldapi:/// -f backend.ldif
```
where the backend.lidf is

```
dn: cn=module,cn=config
objectClass: olcModuleList
cn: module
olcModulepath: /usr/lib64/openldap
olcModuleload: back_hdb

dn: olcDatabase=hdb,cn=config
objectClass: olcDatabaseConfig
objectClass: olcHdbConfig
olcDatabase: {2}hdb
olcSuffix: dc=imperial,dc=ac,dc=uk
olcDbDirectory: /var/lib/ldap
olcRootDN: cn=admin,dc=imperial,dc=ac,dc=uk
olcRootPW: {SSHA}JB4OE4FtKdzd9hlxIrZQhfPct2I+Xbg1<-- the hash string obtained in the previous step
olcDbConfig: set_cachesize 0 2097152 0
olcDbConfig: set_lk_max_objects 1500
olcDbConfig: set_lk_max_locks 1500
olcDbConfig: set_lk_max_lockers 1500
olcDbIndex: objectClass eq
olcLastMod: TRUE
olcMonitoring: TRUE
olcDbCheckpoint: 512 30
olcAccess: to attrs=userPassword by dn="cn=admin,dc=imperial,dc=ac,dc=uk" write by anonymous auth by self write by * none
olcAccess: to attrs=shadowLastChange by self write by * read
olcAccess: to dn.base="" by * read
olcAccess: to * by dn="cn=admin,dc=imperial,dc=ac,dc=uk" write by * read
```
Restore from the LDAP database backup. The backup procedures are presented later in this document.

```
# ldapadd -x -W -D "cn=admin,dc=imperial,dc=ac,dc=uk" -f db.ldif
```
### Step 4: SSL/TLS Security
Last, configure the TLS certs and keys.

```
# cp /etc/pki/tls/certs/server.* /etc/openldap/cacerts/
# chown ldap. /etc/openldap/cacerts/*

# ldapmodify -Y EXTERNAL -H ldapi:/// < tls.ldif
SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0

# service sldap restart
Stopping slapd:                                            [  OK  ]
Starting slapd:                                            [  OK  ]
```
where the tls.ldif is:

```
dn: cn=config
add: olcTLSCertificateFile
olcTLSCertificateFile: /etc/openldap/cacerts/server.crt
-
add: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/openldap/cacerts/server.key
```
## Client Setup
### CentOS 5.6
First, we have to make sure the LDAP clients are installed. Also, make sure to remove sssd since it is the source of all troubles.

```
# yum -y install openldap-clients
```
Make sure the client can connect to the server through SSL/TLS by copying the "server.csr" file to the /etc/openldap/cacerts directory.

```
# scp cccad1.doc.ic.ac.uk:/etc/openldap/cacerts/server.csr
/etc/openldap/cacerts/.
```
Make sure the following lines are in the /etc/ldap.conf file. You many need to comment out the original 'base' entry in the file.

```
base dc=imperial,dc=ac,dc=uk
uri ldap://cccad1.doc.ic.ac.uk
ssl start_tls
tls_cacertdir /etc/openldap
pam_password crypt
#pam_filter &(objectclass=posixaccount)(description=staff)
```
Make sure the following lines are in the /etc/openldap/ldap.conf file.

```
URI ldap://cccad1.doc.ic.ac.uk
BASE dc=imperial,dc=ac,dc=uk
TLS_CACERTDIR /etc/openldap
TLS_REQCERT allow
```
At last, we enable the LDAP authentication for system login process.

```
# authconfig --update \
--enableldap --useshadow --enableldapauth --enablelocauthorize \
--enableldaptls \
--ldapserver=ldap://cccad1.doc.ic.ac.uk/ \
--ldapbasedn=dc=imperial,dc=ac,dc=uk
```
### Centos 6.3
First, we have to make sure the LDAP clients are installed. Also, make sure to remove sssd since it is the source of all troubles.

```
# yum -y install openldap-clients nss-pam-ldapd
# yum -y remove sssd
```
Make sure the client can connect to the server through SSL/TLS by copying the "server.csr" file to the /etc/openldap/cacerts directory.

```
# scp cccad1.doc.ic.ac.uk:/etc/openldap/cacerts/server.csr
/etc/openldap/cacerts/.
```
Create or overwrite the /etc/openldap/ldap.conf file as:

```
# /etc/openldap/ldap.conf
URI ldaps://cccad1.doc.ic.ac.uk/
BASE dc=imperial,dc=ac,dc=uk
TLS_CACERTDIR   /etc/openldap/cacerts
TLS_REQCERT allow
```
Create or overwrite the /etc/nslcd.conf file as:

```
# /etc/nslcd.conf
uid nslcd
gid ldap
uri ldap://cccad1.doc.ic.ac.uk/
base dc=imperial,dc=ac,dc=uk
tls_cacertdir /etc/openldap/cacerts
ssl start_tls
tls_reqcert allow
```
Create or overwrite the /etc/pam_ldap.conf file by

```
# /etc/pam_ldap.conf
base dc=imperial,dc=ac,dc=uk
uri ldap://cccad1.doc.ic.ac.uk/
tls_cacertdir /etc/openldap/cacerts
pam_password md5
ssl start_tls
tls_reqcert allow
# uncomment the following line to restrict the node for staff only
#pam_filter &(objectclass=posixaccount)(description=staff)
```
At last, we enable the LDAP authentication for system login process.

```
# authconfig --update \
--enableldap --useshadow --enableldapauth --enablelocauthorize \
--enableldaptls \
--ldapserver=ldap://cccad1.doc.ic.ac.uk/ \
--ldapbasedn=dc=imperial,dc=ac,dc=uk \
    --disablesssd --disablesssdauth
```
## Managing User Accounts
### Listing the LDAP database
```
# ldapsearch -x
# ldapsearch -x "uid=foobar"
```
### Adding new user account
```
# ldapadd -x -W -D "cn=admin,dc=imperial,dc=ac,dc=uk" -f new.ldif
```
where the contents of the new.ldif file are

```
dn: uid=foobar,ou=people,dc=imperial,dc=ac,dc=uk
uid: foobar
cn: Bar Foo
objectClass: account
objectClass: posixAccount
objectClass: top
objectClass: shadowAccount
userPassword: xxxxxxxxxxxxxxxxxxxxxxxxxxxx
shadowMin: 0
shadowMax: 99999
shadowWarning: 7
loginShell: /bin/tcsh
uidNumber: 1234
gidNumber: 1201
homeDirectory: /homes/foobar
gecos: Bar Foo
```
Note: the uid, cn, userPassword, uidNumber, gidNumber, homeDirectory, gecos must be modified for each new user account before applying the new.ldif file. The password can be generated by the slappasswd command, which is available only on the LDAP server.

* The above instruction assumes that the new user has already got a home directory managed by CSG. However, if one hasn't (e.g. temporary visitors, users from the other department), we have to create a home directory (which is accessable by all the cluster machines) for that user. This can be done is two ways:

1) Go to cccad3, create a new user (add he/she to the cc group if necessary). The home directory will then be /mnt/data/cccad3/<user name>

```
#  useradd <user name> -u <uid> -g <gid>
```
2) Go to the web interface of ccnas, create a new user. The home directory will then be /mnt/ccnas/<user name>

* It is also recommended to set disk quota for every new user.

```
#  equota <user name>
```
### Removing existing user account
```
# ldapdelete -x -W -D 'cn=admin,dc=imperial,dc=ac,dc=uk' 'uid=foobar,ou=people,dc=imperial,dc=ac,dc=uk'
```
### Modify user password
```
# ldapmodify -x -W -D 'cn=admin,dc=imperial,dc=ac,dc=uk' -f mod.ldif
```
where the contents of the mod.ldif file are

```
dn: uid=foobar,ou=people,dc=imperial,dc=ac,dc=uk
changetype: modify
replace: userPassword
userPassword: xxxxxxxxxxxxxxxxxxxxxx
```
Again, the password can be generated by the slappasswd command.

### Modify other user information
The command is the same as the password modification, but multiple fields can be modified at the same time. To access the restricted nodes (e.g. cccad2, maxnode1, maxnode2, etc.), the description of an user must be set to be "staff".

```
dn: uid=foobar,ou=people,dc=imperial,dc=ac,dc=uk
changetype: modify
replace: loginShell
loginShell: /bin/bash
-
add: description
description: student
-
delete: gecos
```
### Backup LDAP database
It is important to backup the content of the LDAP database regularly. The following command store all user contents in a single file, which can be used to restore the LDAP database if needed. The slapcat command dumps the raw contents in the LDAP database. The 'sed' command is used to filter out the automatically created contents which has no use in database restoring.

```
# slapcat | sed '/^structural/d;/^entry/d;/^creat/d;/^modif/d;' >
db.ldif
```

### Useful scripts
You will find useful scripts to do the above on cccad1 in /root/ldap.
