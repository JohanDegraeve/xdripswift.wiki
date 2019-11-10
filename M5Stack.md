- [M5StackManager](#M5StackManager)
- [M5StackManaging](#M5StackManaging)

# <a name="M5StackManager"></a>M5StackManager

One instance of M5StackManager needs to be created, which is done in RootViewController.

- it reads the list of known M5Stacks from core data, and for each M5Stack that has shouldconnect = true, it will create an instance of M5StackBluetoothTransmitter, for this M5Stack.

- as a result it also has a list of instances of M5StackBluetoothTransmitter.

- keeps track of connection status, if an M5Stack re-connects, it checks if parameter needs to be sent

- observes changes in userdefaults: wifi names and passwords, nightscout url, bloodglucose unit, nightscout API secret and sends the udpate to the connected M5Stack

- has a public function sendLatestReading with optional parameter M5Stack. If M5Stack is not nil, then the latest reading will be sent to this M5Stack only, otherwise to all connected M5Stacks. This function is used in RootViewController which is informed if there's new readings from the CGMTransmitter

- conforms to M5StackManaging

# <a name="M5StackManaging"></a>M5StackManaging

Defines functions used in M5StackViewController

Here a description of where those functions are used

- startScanningForNewDevice : called when user clicks scan button

- stopScanningForNewDevice : when scanning and user clicks cancel button

- connect : user clicks 'always connect', need to try to connect to the M5Stack

- m5StackBluetoothTransmitter : returns the m5StackBluetoothTransmitter for a specific M5Stack

- deleteM5Stack : when user clicks delete, M5stack to be permanently deleted. Or when user has scanned for a new M5Stack and clicks 'cancel' with clicking 'Save'.

- m5Stacks : returns list of M5Stacks known currently

- updateNeeded : called when update of M5Stack is needed, example user changes textColor in M5StackViewController, but M5Stack is not connected, an M5StackManager will need to send the new textColor as soon as it reconnects. That's why M5StackViewController will call updateNeeded

- setBluetoothTransmitterToNil : deinit's bluetoothTransmitter, which will also disconnect it. Called when user clicks disconnect