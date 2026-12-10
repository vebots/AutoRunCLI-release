# AutoRunCLI-release

[日本語版はこちら](README.ja.md)

AutoRunCLI is a Windows application for controlling the vehicle and communicating with external sensors and the AutoRunUI application.

## Before Running

After downloading, the application can be launched by simply executing the `.exe` file. However, before starting the application, please ensure that all required hardware devices are connected and properly configured.

## Required Hardware

The following devices must be connected to the Windows PC:

- GNSS receiver
- VectorNav IMU
- Lawicel CAN-USB adapter

## Network Requirements

The Windows PC must be connected to a local network, such as a mobile Wi-Fi router or a wireless LAN.

Before running the application, make sure that you know the IPv4 address of the Windows PC. This address will be required when configuring AutoRunUI.

You can check the IPv4 address by opening a Command Prompt and running:

```cmd
ipconfig
```

## Sensor and CAN Configuration

Open `AutoRunConfig.json` and edit the `Port` section according to your hardware configuration.

### GNSS Port

Specify the COM port number of the GNSS receiver that outputs **NMEA GGA** messages.

Example:

```json
"GNSS": "COM3"
```

### IMU Port

Specify the COM port number of the **VectorNav IMU** that outputs **VNYMR** messages.

Example:

```json
"IMU": "COM4"
```

### CAN-USB Adapter

Specify the adapter name of the **Lawicel CAN-USB** device.

Example:

```json
"LawicelCANUSB": "LW7662TD"
```

### LAWICEL CANUSB DLL

`canusbdrv.dll` is not included in this release due to licensing restrictions. If AutoRunCLI requires this DLL, download the official CANUSB DLL driver package from the [LAWICEL CANUSB support page](https://www.canusb.com/support/canusb-support/) and place the **32-bit `canusbdrv.dll`** in the same folder as `AutoRunCLI.exe`.

AutoRunCLI uses the 32-bit DLL regardless of whether Windows is 32-bit or 64-bit. See the official support page for installation details.

## AutoRunUI Configuration

Open `config.json` and configure the `UI` section.

Specify the IP address of the Android tablet on which **AutoRunUI** is installed.

Example:

```json
"UI": {
    "TabletIPAddress": "192.168.1.100"
}
```

### Important Notes

- The Windows PC and the Android tablet must be connected to the same local network.
- The Android tablet must have AutoRunUI installed.
- The IP address configured in `config.json` must match the current IP address of the Android tablet.
- The Windows PC must be reachable from the Android tablet through the local network.

## Pre-Launch Checklist

Before starting AutoRunCLI, verify the following:

- [ ] GNSS receiver is connected and transmitting NMEA GGA messages.
- [ ] VectorNav IMU is connected and transmitting VNYMR messages.
- [ ] Lawicel CAN-USB adapter is connected and recognized by Windows.
- [ ] Correct COM port numbers are configured in `AutoRunConfig.json`.
- [ ] Correct CAN-USB adapter name is configured in `AutoRunConfig.json`.
- [ ] If required, the appropriate `canusbdrv.dll` downloaded from the official LAWICEL page is in the same folder as `AutoRunCLI.exe`.
- [ ] Windows PC is connected to the network.
- [ ] IPv4 address of the Windows PC is available for AutoRunUI configuration.
- [ ] Android tablet is connected to the same local network as the Windows PC.
- [ ] Android tablet IP address is correctly configured in `config.json`.

## Launching the Application

Once all hardware connections and configuration settings have been verified, start AutoRunCLI by executing the provided `.exe` file.

If the configuration is correct and all devices are connected, AutoRunCLI will begin communicating with the GNSS receiver, VectorNav IMU, CAN-USB adapter, and AutoRunUI.
