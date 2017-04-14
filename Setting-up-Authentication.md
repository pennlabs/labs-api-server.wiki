Authentication for the PennMobile server uses [Shibboleth](https://shibboleth.net/), a federated identity platform. The setup for this is quite convoluted, so bear with the install directions.

## Requesting

Email weblogin-help@isc.upenn.edu to request integration with PennKey SSO. You should provide the URL and they will guide you through the process.

## Setup

```shell
$URL=https://api.pennlabs.org
```

1) Install Shibboleth and apache

```shell
sudo apt-get install apache2 libapache2-mod-shib2
```

2) Check Metadata service to verify installation

```shell
wget $URL/Shibboleth.sso/Metadata
```

3) Edit `/etc/shibboleth/shibboleth2.xml`

```xml
<ApplicationDefaults entityID="$URL/shibboleth"
<SSO entityID="https://idp.pennkey.upenn.edu/idp/shibboleth"
<MetaDataProvider <!-- uncomment this -->
```

4) Download `metadata.xml`

```
wget -O metadata.xml https://idp.pennkey.upenn.edu/md/saml2-idp.pennkey.upenn.edu-metadata.xml
```

5) Test on CGI using Perl

`/etc/apache/apache2.conf`
```xml
<Location /secure>
        Options +ExecCGI
        AddHandler cgi-script .cgi
        AuthType shibboleth
        ShibRequestSetting requireSession 1
        ShibRequestSetting exportAssertion 1
        require valid-user
</Location>
```

`/var/www/html/secure/index.cgi`
```perl
#!/usr/bin/perl

print "Content-type: text/plain; charset=utf-8\n\n";

for $key (sort keys %ENV) {
  print qq($key="$ENV{$key}"\n);
}
```

6) Proxying?