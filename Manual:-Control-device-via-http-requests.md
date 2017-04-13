# List of commands

URL | Action | Password-protected
----|------- |--------------------
/reboot | Reboots device | Yes
/update | Uploads firmware | Yes
/edit | Uploads file to internal storage | Yes
/config | Configuration and maintains page | Yes
/state | Full state .xml data for AJAX | No
/pull | Short state for partners devices | No
/push | *Not implemented* Uploads short state from partners devices | No
/all | Internal debug data | No
/set?1201=1 | Set input by gid | No
/heater?eco=1 | Set ECO 1 - on, 0 - off | No
/heater?reload=1 | Reload heater parameters from *relays.xml* | No
/heater?t1=25 | Set Zone1 current temperature | No
/heater?t2=25 | Set Zone2 current temperature | No
Other | Serve file from internal storage | secure.xml-controlled