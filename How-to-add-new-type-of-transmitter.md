### This page needs to be udpated - bluetooth modules are currently being redesigned

- [Summary](#summary)
- [Steps for adding new transmitter types](#newtransmitters)
	- [update CGMTransmitter.swift](#updatecgmtransmitterswift)
	- [conform to protocol BluetoothTransmitterDelegate](#protocolbluetoothtransmitterdelegate)
		- [centralManagerDidConnect](#centralManagerdidconnect)
		- [centralManagerDidFailToConnect](#centralmanagerdidfailtoconnect)
		- [centralManagerDidDisconnectPeripheral](#centralmanagerdiddisconnectperipheral)
		- [centralManagerDidUpdateState](#centralManagerDidUpdateState)
		- [peripheralDidUpdateNotificationStateFor](#peripheraldidupdatenotificationstatefor)
		- [peripheralDidUpdateValueFor](#peripheraldidupatevaluefor)
	- [conform to protocol CGMTransmitter](#protocolCGMTransmitter)
		- [address](#address)
		- [name](#name)
		- [startScanning](#startScanning)
                - [getConnectionStatus](#getConnectionStatus)
                - [initiatePairing](#initiatePairing)
                - [reset](#reset)
	- [extend class BluetoothTransmitter](#extendclassbuetoothtransmitter)
		- [initialize the super class BluetoothTransmitter](#initializebluetoothtransmitter)
			- [BluetoothTransmitter.DeviceAddressAndName](#deviceaddressname)
			- [CBUUID\_Advertisement](#cbuuidadvertisement)
			- [CBUUID\_Service](#cbuuidservice)
			- [CBUUID\_ReceiveCharacteristic](#cbuuidreceivecharacteristic)
			- [CBUUID\_WriteCharacteristic](#cbuuidwritecharacteristic)
	- [add a property of type CGMTransmitterDelegate](#protocolcgmtransmitterdelegate)
		- [cgmTransmitterDidConnect](#cgmTransmitterDidConnect)
		- [cgmTransmitterDidDisconnect](#cgmTransmitterDidDisconnect)
		- [didUpdateBluetoothState](#didUpdateBluetoothState)
		- [newSensorDetected](#newSensorDetected)
		- [sensorNotDetected](#sensorNotDetected)
		- [cgmTransmitterInfoReceived](#cgmTransmitterInfoReceived)
		- [transmitterNeedsPairing](#transmitterNeedsPairing)
	- [Implement the specific protocol](#implementtheprotocol)
		- [Functions and properties available in transmitter classes](#functionsandpropertiesavailableintransmitterclasses)
			- [Functions in BluetoothTransmitter classes](#functionsinbluetoothtransmitterclasses)
				- [disconnect](#disconnect)
				- [startScanning](#startScanning)
				- [writeDataToPeripheral(data:Data, type:CBCharacteristicWriteType) -> Bool](#writeDataToPeripheral)
				- [writeDataToPeripheral(data:Data, characteristicToWriteTo:CBCharacteristic, type:CBCharacteristicWriteType) -> Bool](#writeDataToPeripheral)
				- [setNotifyValue](#setNotifyValue)
- [Available CGM transmitter classes](#availablecgmtransmitterclasses)
	- [MiaoMiao](#MiaoMiao)
	- [xDripG4](#xDripG4)
	- [Dexcom G5](#DexcomG5)
        - [Dexcom G6](#DexcomG6)
        - [Bubble](#Bubble)
        - [Droplet-1](#Droplet-1)
- [Use a transmitter class](#useatransmitterclass)
	

# <a name="summary"></a>Summary

BluetoothTransmitter.swift defines the class **BluetoothTransmitter**, which implements the bluetooth protocol applicable to any 
type of peripheral and that works with only a receive and a transmit characteristic. 
The class handles the scanning, connect, services discovery, characteristics discover, subscribing to characteristic,
connect and reconnect, connect after app launch 
(app needs to connect at least once, then it will remember the address and reconnect automatically at next launch)
It will also cancel the connection when there's no more reference to an instance of the class (deinit is called)

If necessary, each of the functions in the protocols CBCentralManagerDelegate and CBPeripheralDelegate can be overriden by the inheriting class. This is necessary for instance of the transmitter uses more than just a receive and a transmit characteristic, like for example Dexcom

The protocol **BluetoothTransmitterDelegate** defines functions that allow to pass bluetooth activity information from the 
BluetoothTransmitter class to a specific transmitter class. Example when a disconnect occurs, the BlueToothTransmitter class 
handles the reconnect but the delegate class can for instance show the connection status to the user. It will be informed about
the connection status via the function centralManagerDidConnect in the BluetoothTransmitterDelegate.

The **CGMTransmitter** protocol defines functions that CGM transmitter classes need to implement.

The CGM transmitter communicates back to the caller via the **CGMTransmitterDelegate** protocol.<br> 
Needs to be conformed to, for instance by a view controller, or manager, .. whatever<br>
This protocol allows passing information like new readings, sensor detected, and also connect/disconnect, bluetooth status change<br>

Following specific transmitter classes exist:<br>

* **CGMMiaoMiaoTransmitter**<br>

* **CGMG4xDripTransmitter**<br>

* **CGMG5Transmitter**<br>

* **CGMG6Transmitter**<br>

* **CGMGNSEntryTransmitter**<br>

* **CGMBlueReaderTransmitter**<br>

* **CGMDroplet1Transmitter**<br>

* **CGMBubbleTransmitter**<br>

* **CGMBluconTransmitter**<br>


# <a name="newtransmitters"></a>Steps to adding new (CGM) transmitter types

For every new type of bluetoothtransmitter you need to

* extend BluetoothTransmitter
* update BluetoothPeripheralType

If it's a CGM transmitter (it could also be a bloodglucose meter that transmits data over bluetooth)

* conform to the protocol CGMTransmitter
* update CGMTransmitter.swift and add a new type

If there's a new category (eg CGM is a category, M5Stack is a category)
* update BluetoothPeripheralCategory and add a new category

## <a name="updatecgmtransmitterswift"></a>update CGMTransmitter.swift

The file is xdrip/Transmitter/CGMBluetoothTransmitter/CGMTransmitter.swift

This file has an enum CGMTransmitterType with a case per type.

Add a new case for the new CGM transmittertype.

The enum is of type String, the type of transmitter needs to be in the string value. This value will be used on the UI, eg for selecting the type of transmitter.

You also need to update the function sensorType, canDetectNewSensor, allowManualSensorStart, defaultBatteryAlertLevel, batteryUnit

## <a name="protocolbluetoothtransmitterdelegate"></a>conform to protocol BluetoothTransmitterDelegate

The protocol is used to pass back information from the BluetoothTransmitter class to the specific Transmitter class.

The functions that need to be implemented:

### <a name="centralManagerdidconnect"><font color="purple">func</font> centralManagerDidConnect()

Called when device disconnects. Can be used to pass information to the user. The new transmitter class can use the protocol CGMTransmitterDelegate 
to pass back this information to a controlling class

### <a name="centralmanagerdidfailtoconnect"></a><font color="purple">func</font> centralManagerDidFailToConnect(error: Error?)

Called when device fails to connect. Probably not useful, but it's there

### <a name="centralmanagerdiddisconnectperipheral"></a><font color="purple">func</font> centralManagerDidDisconnectPeripheral(error: Error?)

Called when device disconnects. Can be used to pass information to the user. The transmitter class can use the protocol CGMTransmitterDelegate 
to pass back this information to a controlling class

### <a name="centralManagerDidUpdateState"></a><font color="purple">func</font> centralManagerDidUpdateState(state: <font color="purple">CBManagerState</font>)

Called when bluetooth state changes, ie when user switches on or off bluetooth. This function also gets called immediately  after startup of the application.<br>
The transmitter class can use the protocol CGMTransmitterDelegate to pass back this information to a controlling class<br>
It can be used by the controlling class to start scanning.

### <a name="peripheraldidupdatenotificationstatefor"></a><font color="purple">func</font> peripheralDidUpdateNotificationStateFor(characteristic: CBCharacteristic, error: Error?)

is called when BluetoothTranmsitter class function 
 peripheral(_ peripheral: CBPeripheral, didUpdateNotificationStateFor characteristic: CBCharacteristic, error: Error?) is called<br>
For instance in the MiaoMiao transmitter class, the implementation will call start reading command.<br>
For other types of transmitters there may be nothing to do.<br>

### <a name="peripheraldidupatevaluefor"></a><font color="purple">func</font> peripheralDidUpdateValueFor(characteristic: CBCharacteristic, error: Error?)

This will be the most important function, because it contains the data that needs to be processed by the specific transmitter class.

## <a name="protocolCGMTransmitter"></a>conform to protocol CGMTransmitter

### <a name="address"></a>address

This function is already implemented in the parent class BluetoothTransmitter, there's no need to implement it.

### <a name="name"></a>name

This function is already implemented in the parent class BluetoothTransmitter, there's no need to implement it.

### <a name="startScanning"></a>startScanning

This function is already implemented in the parent class BluetoothTransmitter, there's no need to implement it.

### <a name="getConnectionStatus"></a>getConnectionStatus

This function is already implemented in the parent class BluetoothTransmitter, there's no need to implement it.

### <a name="initiatePairing"></a>initiatePairing

This allows the user to initiate the pairing. Eg for Dexcom G5 and G6, the app needs to be in the foreground to do the pairing. When it's detected that the device needs pairing, a notification will be fired. This allows the user to open the app, at that moment the function initiatePairing can be called, and then a message can be sent back to the transmitter. For the moment only used for Dexcom G5 and G6

For other transmitter types, this can be an empty function

### <a name="reset"></a>reset

Allows user to initate a reset transmitter. Only applicable for Dexcom G5 and G6

For other transmitter types, this can be an empty function

## <a name="extendclassbuetoothtransmitter"></a>extend class BluetoothTransmitter

A new transmitter class needs to extend BluetoothTransmitter and

### <a name="initializebluetoothtransmitter"></a>initialize the super class BluetoothTransmitter

the signature of the initializer of the super class BluetoothTransmitter is<br>

<font color="purple">init</font>(addressAndName:<font color="#516374">BluetoothTransmitter.DeviceAddressAndName</font>, 
CBUUID\_Advertisement:<font color="purple">String</font>, 
CBUUID\_Service:<font color="purple">String</font>, 
CBUUID\_ReceiveCharacteristic:<font color="purple">String</font>, 
CBUUID\_WriteCharacteristic:<font color="purple">String</font>) {
  
#### <a name="deviceaddressname"></a>BluetoothTransmitter.DeviceAddressAndName

If the app never connected to the device, then we don't know it's name and address as the device itself is going to send.<br> 
Possibly we have an expected device name. Not all devices have a predefined device name (example xdrip/xbridge have different names).<br>
Usually, if there's no expected device name, there will be a CBUUID\_Advertisement<br>

If the app connected before, then we have the address (should be stored in the settings or somewhere) which needs to be set during
initialization

DeviceAddressAndName is an enum with two cases :

* alreadyConnectedBefore in which case we add the address and name as stored in the settings or database.
The app will only connected to a device if it has the same address.

* notYetConnected if we have an expected name, then it's added, if we don't then we pass nil<br>
The app will connected to a device if the name starts with the expected name, or in case the expected name is nil, it will connect

#### <a name="cbuuidadvertisement"></a>CBUUID\_Advertisement
optional<br>
If not nil then the app will scan for devices that advertise with this specific UUID.
The advantage of scanning with advertisement UUID is that the app can also scan while in the background.

#### <a name="cbuuidservice"></a>CBUUID_Service

The service UUID

#### <a name="cbuuidreceivecharacteristic"></a>CBUUID\_ReceiveCharacteristic

receive characteristic UUID, the BlueToothTransmitter class will take care of subscribing to it

#### <a name="cbuuidwritecharacteristic"></a>CBUUID\_WriteCharacteristic

write characteristic UUID

## <a name="protocolcgmtransmitterdelegate"></a>add a property of type CGMTransmitterDelegate

The new transmitter class needs to store a property of type CGMTransmitterDelegate<br>
This is used to pass back information to the controller<br>

Define it as a weak var

Functions in CGMTransmitterDelegate:

### <a name="cgmTransmitterDidConnect"></a>cgmTransmitterDidConnect

When the transmitter is connected<br>
This will typically be called in centralManagerDidConnect, however it could be that the class decides to call this at a
later stage, for example when subscribing to receive characteristic is done.

### <a name="cgmTransmitterDidDisconnect"></a>cgmTransmitterDidDisconnect

When the transmitter is disconnected<br>
This will typically be called in centralManagerDidDisConnect

### <a name="didUpdateBluetoothState"></a>didUpdateBluetoothState

When the bluetooth status changes<br>
This will typically be called in centralManagerDidUpdateState

### <a name="newSensorDetected"></a>newSensorDetected

When a new sensor is detected, only applicable to transmitters that have this functionality

### <a name="sensorNotDetected"></a>sensorNotDetected

When a sensor is not detected, only applicable to transmitters that have this functionality

### <a name="cgmTransmitterInfoReceived"></a>cgmTransmitterInfoReceived

This is the most important function, it passes new readings to the delegate

also battery info, sensor state, firmware & hardware info if applicable

### <a name="transmitterNeedsPairing"></a>transmitterNeedsPairing

The transmitter needs pairing, app should give warning to user to keep the app in the foreground

## <a name="implementtheprotocol"></a>Implement the transmitter protocol

The specific protocol needs to be implemented.

See as example already existing cgm transmitter classes.

All functions in the parent class can be overriden.

Following additional functions can be used :

### <a name="functionsandpropertiesavailableintransmitterclasses"></a>Functions and properties available in transmitter classes

#### <a name="functionsinbluetoothtransmitterclasses"></a>Functions in BluetoothTransmitter classes

These functions should only be used by classes that extend the BluetoothTransmitter class.

##### <a name="disconnect"></a>disconnect

will call centralManager.cancelPeripheralConnection

##### <a name="startScanning"></a>startScanning

Will scan for the device.<br>
This should only be used the first time the app connects to a specific device and should not be done for transmittertypes that 
start scanning at initialization<br>

##### <a name="writeDataToPeripheral"></a>writeDataToPeripheral(data:Data, type:CBCharacteristicWriteType)  -> Bool

calls peripheral.writeValue for characteristic CBUUID\_WriteCharacteristic<br>

Make sure that the parent class has initialized the parameter writeCharacteristic.<br>
This may not be the case of the deriving transmitter class has overriden the method func peripheral(_ peripheral: CBPeripheral, didDiscoverCharacteristicsFor service: CBService, error: Error?)

##### <a name="writeDataToPeripheral"></a>writeDataToPeripheral(data:Data, characteristicToWriteTo:CBCharacteristic, type:CBCharacteristicWriteType)  -> Bool

calls peripheral.writeValue for characteristic that is given as argment : characteristicToWriteTo

##### <a name="setNotifyValuefunc"></a>setNotifyValue(_ enabled: Bool, for characteristic: CBCharacteristic)

calls setNotifyValue for characteristic with value enabled

# <a name="availablecgmtransmitterclasses"></a>Available CGM transmitter classes

## <a name="MiaoMiao"></a>MiaoMiao 

MiaoMiao transmitter is fully implemented<br>
class CGMMiaoMiaoTransmitter

## <a name="xDripG4"></a>xDripG4

xDripG4 transmitter is fully implemented<br>
class CGMG4xDripTransmitter

## <a name="DexcomG5"></a>Dexcom G5

class CGMG5Transmitter

* no backfilling

## <a name="DexcomG6"></a>Dexcom G6

class CGMG6Transmitter

* same functionality as Dexcom G5

## <a name="Bubble"></a>Bubble

## <a name="Droplet-1"></a>Droplet-1

# <a name="useatransmitterclass"></a>Use a Transmitter class

This is done in RootViewController and can be ignored for new transmitter types

* conform to protocol CGMTransmitterDelegate

* implement the functions in CGMTransmitterDelegate

  * cgmTransmitterDidConnect :  Called when the transmitter has connected. The function gives the name and address.<br>
Store the address in permanent storage, next time the transmitter is initialized, give it the address value<br>
It will ease the initial connect

  * cgmTransmitterDidDisconnect : To give info to the user that the transmitter has disconnected, if needed to give that info.

  * deviceDidUpdateBluetoothState : Gives the status of Bluetooth (on/off ..)<br>
Specifically useful if first scan still needs to occur. May not be useful at all for instance transmitter class CGMG5Transmitter will start scanning by itself, there's no need for the controller to call startScanning, but it's allowed.

  * newSensorDetected : Typically for MiaoMiao, can be used to automatically start the sensor, no need to ask the user to do this.

  * sensorNotDetected : Typically for MiaoMiao

  * func cgmTransmitterInfoReceived(glucoseData:inout [RawGlucoseData], transmitterBatteryInfo:TransmitterBatteryInfo?, sensorState:SensorState?, sensorTimeInMinutes:Int?, firmware:String?, hardware:String?)
Can contain lots of data, like new readings (raw readings), ...

  * cgmTransmitterNeedsPairing : Warn the user that app should be opened

  * successfullyPaired : Inform the user that the transmitter successfully paired

  * pairingFailed : Warn user that pairing failed

  * reset(successful: Bool) : give result of transmitter reset
  
* Define a variable of type CGMTransmitter and initialize it with any of the transmitter classes

  * In intializer, give it the address if known, or nil if not. If needed also transmitter id and pass it the CGMTransmitterDelegate
  * If necessary start scanning. When ? 
    * Not before didUpdateBluetoothState is called with status .poweredOn 
    * When user choses to start scanning
    * Example Dexcom G5 : there's no need to start scanning, it's done by the class itself. This is possible because in case of Dexcom G5, there's an advertising ID (can scan while app is in the background) and we know the expected devicename.
    * Example MiaoMiao and xDripG4 : first time (ie never connected to the device before, eg after app install or when user changes/selects type of transmitter) - after user choses to start scanning, via UI button
    * In any case, for all type of transmitters, as soon as cgmTransmitterDidConnect is called, read the device address, store it permenant, and next type the app launches, read the address from permanent storage, and pass it in the Transmitter initializer. There's no need to start scanning for this case. The app will try to connect to the a device with the known address

  
