Introduction
-------------
HP System Health Application and Command Line Utilities

Usage Samples
=============

Capture complete Management configuration
-----------------------------------------

```sh
hponcfg -a -w /tmp/hp-config.xml
```

Change iLO password
-------------------
copy the following text into the `/tmp/reset_ilo_pass.xml` file:

```xml
<RIBCL VERSION="2.0">
  <LOGIN USER_LOGIN="Administrator" PASSWORD="password">
    <USER_INFO MODE="write">
      <MOD_USER USER_LOGIN="Administrator">
        <PASSWORD value="password specify here only"/>
      </MOD_USER>
    </USER_INFO>
  </LOGIN>
</RIBCL>
```
change the password in the specified field and run the command below:

```sh
hponcfg -w -f /tmp/reset_ilo_pass.xml
```