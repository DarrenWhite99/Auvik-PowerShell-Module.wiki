### Get-AuvikDevicesInfo
Description: Returns Device Information  

    Options: [-ID <List of Device IDs>] [-IncludeDetailFields <discoveryStatus,components,connectedDevices,configurations,manageStatus,interfaces>]  
    Options: [-Tenants <List of Tenant IDs>] [-Networks <List of Network IDs>]  
        [-MakeModel <Match for Make/Model>] [-VendorName <Match for Vendor>]  
        [-ModifiedAfter <Datestamp for earliest record>]  
        [-IncludeDetailFields <discoveryStatus,components,connectedDevices,configurations,manageStatus,interfaces>]  
        [-Status <online|offline|unreachable|testing|unknown|dormant|notPresent|lowerLayerDown>]  
        [-DeviceType <unknown|switch|l3Switch|router|accessPoint|firewall|workstation|server|storage|printer|copier|hypervisor|multimedia|phone|tablet|handheld|virtualAppliance|bridge|controller|hub|modem|ups|module|loadBalancer|camera|telecommunications|packetProcessor|chassis|airConditioner|virtualMachine|pdu|ipPhone|backhaul|internetOfThings|voipSwitch|stack|backupDevice|timeClock|lightingDevice|audioVisual|securityAppliance|utm|alarm|buildingManagement|ipmi|thinAccessPoint|thinClient>]  

### Get-AuvikDevicesDetails
Description: Returns Device Details  

    Options: [-ID <List of Device IDs>]  
    Options: [-Tenants <List of Tenant IDs>] [-ManagedStatus <True|False|Null>]  
        [-SNMPDiscovery <disabled|determining|notSupported|notAuthorized|authorizing|authorized|privileged>]  
        [-WMIDiscovery <disabled|determining|notSupported|notAuthorized|authorizing|authorized|privileged>]  
        [-LoginDiscovery <disabled|determining|notSupported|notAuthorized|authorizing|authorized|privileged>]  
        [-VMWareDiscovery <disabled|determining|notSupported|notAuthorized|authorizing|authorized|privileged>]  

### Get-AuvikDevicesExtendedDetails
Description: Returns Extended Device Information. Information varies by Device Type  

    Options: [-ID <List of Device IDs>]  
    Options: [-Tenants <List of Tenant IDs>] [-ModifiedAfter <Datestamp for earliest record>]  
        [-DeviceType <unknown|switch|l3Switch|router|accessPoint|firewall|workstation|server|storage|printer|copier|hypervisor|multimedia|phone|tablet|handheld|virtualAppliance|bridge|controller|hub|modem|ups|module|loadBalancer|camera|telecommunications|packetProcessor|chassis|airConditioner|virtualMachine|pdu|ipPhone|backhaul|internetOfThings|voipSwitch|stack|backupDevice|timeClock|lightingDevice|audioVisual|securityAppliance|utm|alarm|buildingManagement|ipmi|thinAccessPoint|thinClient>]  