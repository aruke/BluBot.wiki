# Raspberry Pi Model 3

## Raspbian Stretch

First, you will need to install python Bluetooth packages in Raspbian.
Open terminal and type/paste this command `sudo apt-get install bluez python-bluez`.

Then, put following code in any accessible file, say `blubot-server.py`.
Sudo permission is needed to run this code. Run it by `sudo python blubot-server.py`.
```
import bluetooth as bt

SERVER_MAC_ADDRESS = "B8:27:EB:2F:69:A3"
BACKLOG = 1
UUID = "00001101-0000-1000-8000-00805F9B34FB"

def server():
    # Create server socket
    server_sock = bt.BluetoothSocket(bt.RFCOMM)
    print 'Creted Server Socket'

    # Start listning
    server_sock.bind((SERVER_MAC_ADDRESS, bt.PORT_ANY))
    server_sock.listen(BACKLOG)

    
    bt.advertise_service(server_sock, "BluBotServer",
                         service_id = UUID,
                         service_classes = [UUID, bt.SERIAL_PORT_CLASS],
                         profiles = [bt.SERIAL_PORT_PROFILE])

    while True:
        print "Accepting connections now.."
        try:
            # Accept conection
            client_sock, address = server_sock.accept()
            print "Accepted Conection from :", str(address)
        except:
            # Close client socket
            if not client_sock:
                client_sock.close()

    # Close server socket
    server_sock.close()

def main():
    server()

if __name__ == '__main__':
    main()
```


## Android Things
TODO