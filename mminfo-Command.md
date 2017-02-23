## mminfo Defined

### NAME

mminfo − NetWorker media database reporting command

### SYNOPSIS

mminfo [ −avV ] [ −o order ] [ −s server ] [ report ] [ query ] [ volname... ]
< report >: [ −m | −p | −B | −S | −X | −r reportspec ]
< query >: [ −c client ] [ −N name ] [ −t time ] [ −q queryspec ]

### Description

Reports information about media and save sets. If no flags are placed with command, will display save set info that completed successfully during the last 24 hours. before using the commands, ensure you are on the server where the NetWorker is installed or through ssh protocol

`# mminfo`

### Commands I Used Already

Query (-q) all save sets from Volume Name (volume=abccompanyvolume-0000), specify to display results from columns Date, Time, Save Time, Client and SSID using (-r) flag

`# mminfo -q " volume=abccompanyvolume-0000 " -r "savetime(22),nsavetime,client,ssid"`


