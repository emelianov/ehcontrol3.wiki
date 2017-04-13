# secure.xml
Note: Values specified in `secure.xml` overrides ssid and ssidpass from `global.xml`.

Parameter | Description | Default
----------|-------------|---------
admin     | Administrator login name | admin
adminpass | Administrator password | password3
ssid      | Access Point SSID | empty
ssidpass  | Access Point password | empty
protect   | File name to allow download by administrator only | /secure.xml

###*Example:*
```xml
<ctrl>
<secure>
<admin>admin</admin>
<adminpass>password3</adminpass>
<ssid>SSID</ssid>
<ssidpass>PASSWORD</ssidpass>
<protect>secure.xml</protect>
<protect>mysecret.html</protect>
</secure>
</ctrl>
```
