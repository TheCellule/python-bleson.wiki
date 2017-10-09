A page to capture and outline the Bleson API roles, primary objects and give examples of expected usage for iterating on the design of the API.

Version 0.1 will focus on Advertising and Observing (scanning) portions of the API.

Core objects

* UUID  (16bit and 128bit)
* Bluetooth Device Address (BD_ADDR)
* Adapter (e.g. represents hci0)
* Device (Bluetooth Device)
* Service
* Characteristic
* Descriptor
* Profile 
* Advertisement
* ScanReponse
* BluetoothClass  (e.g. HRM)

Roles

1. Advertiser
1. Observer
1. Peripheral
1. Central



Observer/Scanning example

    from signal import pause
    from bleson import AdapterManager
    from bleson.roles import Observer

    adapter = AdapterManager.get_adapter()   # default to first found HCI device
    observer = Observer(adapter)

    def advertisment_update(device):
        print(device.device_name)
        print(device.tx_power)
        print(device.rssi)
        print(device.advertisement)  # instance of 'Advertisement'

    observer.on_scan_response = advertisment_update
    observer.start()
    pause()


Advertiser example

    from signal import pause
    from bleson import AdapterManager
    from bleson import Advertisement
    from bleson.roles import Advertiser

    adapter = AdapterManager.get_adapter()   # defaults to first found HCI device
    advertiser = Advertiser(adapter)
    advertisement = Advertisement(device_name="bleson")

    advertiser.data = advertisement

    advertiser.start()
    pause()

