![](images/FHEM-example.png)

# Connection
## With MQTT Broker:
```
define mymqttbroker MQTT2_CLIENT mymqttbroker:1883
attr mymqttbroker clientId fhem
attr mymqttbroker username user
```
afterwards set the password

# Create Device for the Car
```
define MyCar MQTT2_DEVICE
attr MyCar IODev mymqttbroker
attr MyCar devicetopic weconnect/0/vehicles/AAABBBCCCDD123456
attr MyCar icon car
attr MyCar room Cars
```
## Readings
Now map the topics you want to use to the MQTT topics: e.g.:
```
attr MyCar readingList $DEVICETOPIC/model:.* model\
$DEVICETOPIC/domains/access/accessStatus/overallStatus:.* accessStatus
```

### A more complex readings definition with Regex
```
attr MyCar readingList $DEVICETOPIC/domains/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)/([0-9a-zA-Z_]+):.* { $TOPIC =~ m,domains/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)/([0-9a-zA-Z_]+),; { "${2}_${3}"=>$EVENT }}\
$DEVICETOPIC/domains/access/([0-9a-zA-Z]+)/doors/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)State:.* { $TOPIC =~ m,domains/access/([0-9a-zA-Z]+)/doors/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)State,; { "${1}_doors_${2}_${3}State"=>$EVENT }}\
$DEVICETOPIC/domains/access/([0-9a-zA-Z]+)/windows/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)State:.* { $TOPIC =~ m,domains/access/([0-9a-zA-Z]+)/windows/([0-9a-zA-Z]+)/([0-9a-zA-Z]+)State,; { "${1}_windows_${2}_${3}State"=>$EVENT }}\
$DEVICETOPIC/domains/fuelStatus/rangeStatus/([0-9a-zA-Z]+)Engine/([0-9a-zA-Z_]+):.* { $TOPIC =~ m,domains/fuelStatus/rangeStatus/([0-9a-zA-Z]+)Engine/([0-9a-zA-Z_]+),; { "rangeStatus_${1}Engine_${2}"=>$EVENT }}\
$DEVICETOPIC/domains/readiness/readinessStatus/([0-9a-zA-Z]+)/([0-9a-zA-Z_]+):.* { $TOPIC =~ m,domains/readiness/readinessStatus/([0-9a-zA-Z]+)/([0-9a-zA-Z_]+),; { "readinessStatus_${1}_${2}"=>$EVENT }}\
$DEVICETOPIC/pictures/statusWithBadge:.* { WriteFile("www/images/$NAME-status-badge.png",$EVENT);;}
```

## Commands
To use commands, you have to map those to writeable topics:
```
attr MyCar setList climatisation:start,stop $DEVICETOPIC/controls/climatisation $EVTPART1\
charging:start,stop $DEVICETOPIC/controls/charging $EVTPART1
```

## Status Icon
If you want to also display the cars status add:
```
attr MyCar readingList $DEVICETOPIC/model:.* model\
$DEVICETOPIC/domains/access/accessStatus/overallStatus:.* accessStatus\
$DEVICETOPIC/pictures/statusWithBadge:.* { WriteFile("www/images/$NAME-status-badge.png",$EVENT);;;;}
attr MyCar devStateIcon { '<img src="fhem/images/' . $name . '-status-badge.png" style="max-width:256px;; max-height:256px;;">' }
```





