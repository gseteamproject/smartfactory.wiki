If your computer connects with Internet through a proxy server, Maven plugin of Eclipse will not update the project artifacts or Maven plugins. The System proxy settings or proxy settings of Eclipse are not detected by Maven plugin. This tutorial shows you the way to enable proxy for Maven in Eclipse.

## Step 1:
Copy and paste the following content in your favorite editor and save it as _settings.xml_ in the given directory.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings
 xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
 <pluginGroups/>
 <proxies>
  <!-- Proxy for HTTP -->
  <proxy>
   <id>optional</id>
   <active>true</active>
   <protocol>http</protocol>
   <username>proxyuser</username>
   <password>proxypass</password>
   <host>proxy.host.net</host>
   <port>80</port>
   <nonProxyHosts>local.net</nonProxyHosts>
  </proxy>

  <!-- Proxy for HTTPS -->
  <proxy>
   <id>optional</id>
   <active>true</active>
   <protocol>https</protocol>
   <username>proxyuser</username>
   <password>proxypass</password>
   <host>proxy.host.net</host>
   <port>80</port>
   <nonProxyHosts>local.net</nonProxyHosts>
  </proxy>
 </proxies>

 <servers/>
 <mirrors/>
 <profiles/>
</settings>
```
**Directory for Linux users:**<br>
_/home/{username}/.m2/_

**Directory for Windows users:**<br>
_C:\Users\{username}/.m2/_

## Step 2:
Modify the _<proxies>_ tag according to your network proxy settings. Leave the username and password empty, if the are appropriate for you.

For example if the proxy host is _cache.javahelps.com_ and the port number is _3128_, your proxy settings should look like this:

```xml
<proxies>
 <!-- Proxy for HTTP -->
 <proxy>
  <id>optional</id>
  <active>true</active>
  <protocol>http</protocol>
  <username></username>
  <password></password>
  <host>cache.javahelps.com</host>
  <port>3128</port>
  <nonProxyHosts>local.net|some.host.com</nonProxyHosts>
 </proxy>

 <!-- Proxy for HTTPS -->
 <proxy>
  <id>optional</id>
  <active>true</active>
  <protocol>https</protocol>
  <username></username>
  <password></password>
  <host>cache.javahelps.com</host>
  <port>3128</port>
  <nonProxyHosts>local.net|some.host.com</nonProxyHosts>
 </proxy>
</proxies>
```

## Step 3:
Open your Eclipse and go to Window &rarr; Preferences

## Step 4:
In the appeared Preferences dialog, expand the Maven &rarr; User Settings

![](https://github.com/gseteamproject/smartfactory/wiki/images/maven-user-settings.png)

## Step 5:
Click on the "Browse" button of User Settings, and select the _settings.xml_.

## Step 6:
Click on the "Update Settings" button to update the settings. If any confirmation dialog appeared, just click "Yes".

## Step 7:
Click "Apply" and "OK" on the Preferences dialog.

Now your Maven plugin is ready to connect through your proxy server.

## See also

[Java Helps / Set Proxy for Maven in Eclipse](http://www.javahelps.com/2015/08/set-proxy-for-maven-in-eclipse.html)