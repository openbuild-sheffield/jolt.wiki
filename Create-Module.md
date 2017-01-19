#Create Module

To create a module add a directory in the 'Sources' directory with the prefix 'Route'

##Info.plist

Each module requires an Info.plist file with the following as a minimum:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Name</key>
    <string>yourmodule</string>
    <key>Routes</key>
    <array>
        <string>RouteYourModule.RouteSample</string>
    </array>
</dict>
</plist>
```