- [M5StackManager](#M5StackManager)
- [M5StackManaging](#M5StackManaging)
- [M5StackBluetoothTransmitter](#M5StackBluetoothTransmitter)
- [M5StacksViewController](#M5StacksViewController)
- [M5StackViewController](#M5StackViewController)

# <a name="M5StackManager"></a>M5StackManager

Conforms to Protocol M5StackManaging

One instance of M5StackManager needs to be created, which is done in RootViewController.

- it reads the list of known M5Stacks from core data, and for each M5Stack that has shouldconnect = true, it will create an instance of M5StackBluetoothTransmitter, for this M5Stack.

- as a result it also has a list of instances of M5StackBluetoothTransmitter.

- keeps track of connection status, if an M5Stack re-connects, it checks if parameter needs to be sent

- observes changes in userdefaults: wifi names and passwords, nightscout url, bloodglucose unit, nightscout API secret and sends the udpate to the connected M5Stack

- has a public function sendLatestReading with optional parameter M5Stack. If M5Stack is not nil, then the latest reading will be sent to this M5Stack only, otherwise to all connected M5Stacks. This function is used in RootViewController which is informed if there's new readings from the CGMTransmitter

- conforms to M5StackManaging

# <a name="M5StackManaging"></a>Protocol M5StackManaging

Defines functions used in M5StackViewController and M5StacksViewController. It's the glue between M5StackManager and UIViewControllers - defines functions to scan for devices, connect/disconnect, delete an M5 stack, change the username, etc

Here a description of where those functions are used

- startScanningForNewDevice : called when user clicks scan button

- stopScanningForNewDevice : when scanning is ongoing and user clicks cancel button

- connect : when user clicks 'always connect', need to try to connect to the M5Stack

- m5StackBluetoothTransmitter : returns the m5StackBluetoothTransmitter for a specific M5Stack

- deleteM5Stack : when user clicks delete, M5stack to be permanently deleted. Or when user has scanned for a new M5Stack and clicks 'cancel' with clicking 'Save'.

- m5Stacks : returns list of M5Stacks known currently

- updateNeeded : called when update of M5Stack is needed, example user changes textColor in M5StackViewController, but M5Stack is not connected, an M5StackManager will need to send the new textColor as soon as it reconnects. That's why M5StackViewController will call updateNeeded

- setBluetoothTransmitterToNil : deinit's bluetoothTransmitter, which will also disconnect it. Called when user clicks disconnect

# <a name="M5StackBluetoothDelegate"></a>M5StackBluetoothDelegate

defines functions to pass back information to delegate

- newBlePassWord : new password received from M5Stack. This is the case where no ble password is set in the ini file on the SD card. The M5Stack will generate a random password each time the M5Stack restarts. At that moment, any instance of the xdrip app can receive the password and authenticate.

- authentication : gives result of M5Stack authentication

- blePasswordMissing : This is the case where a password is set in the ini file on the SD card. The same password must be set in the xdrip app, which is not the case

- m5StackResetRequired : This is the case where no ble password is set in the ini file on the SD card. The M5Stack already created a password during a previous startup phase. The xdrip app doesn't know that password. In order to get a new random password, the M5Stack must be reset

- didConnect : the M5Stack connected to the xdrip app. It doensn't mean successfully authenticated or so, it just means Bluetooth Connect

- didDisconnect : the M5Stack discconnected to the xdrip app.

- deviceDidUpdateBluetoothState : centralManagerDidUpdateState is called, see protocol CBCentralManagerDelegate in iOS bluetooth documentation. It is important to know because it allows to decide on start scanning for example.

- error : to send error messages to the delegate

- isReadyToReceiveData : M5Stack is fully connected and authenticated, ready to receive data (readings, ...)

- isAskingForAllParameters : M5Stack is asking an update of all parameters (readings, ...)


# <a name="M5StackBluetoothTransmitter"></a>M5StackBluetoothTransmitter

M5StackBluetoothTransmitter has two delegates of type M5StackBluetoothDelegate

One "fixed" (named m5StackBluetoothTransmitterDelegateFixed) and one "variable" (named m5StackBluetoothTransmitterDelegateVariable)

The fixed one will be assigned a value during initialization. It's assigned to an instance of M5StackManager who is responsible of keeping track of all the created M5Stack bluetooth transmitter and who wants to be informed about connection status etc. It's an implicitly unwrapped optional (assigned a value during object init) and private, can not be changed

The variable one is optional and public. It can be assigned a value during life time or be assigned to nil. It's used by M5StacksViewController and M5StackViewController which will assign the value to self during configuration or (if applicable) when a new M5Stack is discovered. 

The two delegates (an instance of M5StackManager and an instance of M5StacksViewController or an instance of M5StackViewController) do not need all protocol functions. Some of them have an empty body.

After connection (initial connect or reconnect),  an authentication will be done. The xdrip app will authenticate itself towards the M5Stack.
After successful authentication, xdrip will sent UTC Time OffSet and the local time.
After that the function isReadyToReceiveData is called for the two delegates

# <a name="M5StacksViewController"></a>M5StacksViewController

UIViewController that shows lit of known M5Stacks (connected and not connected)

Allows to add new M5Stack

# <a name="M5StackViewController"></a>M5StackViewController

UIViewController that allows to start scanning for new M5Stack

Allows changing textColor, backgroundColor, rotation, ...
