# SenZ Admin Panel
[![API](https://img.shields.io/badge/API-documentation-success.svg?style=for-the-badge&logo=appveyor)](https://senzadmin.herokuapp.com/apidoc/) [![npm](https://img.shields.io/npm/v/senz)](https://www.npmjs.com/package/senz) ![GitHub](https://img.shields.io/github/license/scorelab/senz) ![Docker](https://img.shields.io/badge/image%20size-397%20MB-blue)

Welcome to the senz wiki!

Admin panel is the view of the software that interact with the user and enable overall control on the devices .It fetches data from multiple sources and present in an interactive way which reduces the complexity of dealing with multiple devices. Such views are built to convincingly stimulate how a user would interact while managing devices in real life. The admin panel is an attempt to reduce the complexity that a user faces while managing devices connected to the senz server.

## How to use
- Generate your signature by logging in the admin panel.
- Create a project.
- Create devices and set the public keys.
- Set the device name corresponding to the public key using the query.

```
SHARE #pubkey <device-public-key> @senz #time <timestamp> ^<device-name> <signature>
```

- Send and receive data using the query.

```
DATA <data-string> @dev2 #time <timestamp> ^<sender-device-name> <signature>
```

- Logout the device from the server.

```
UNSHARE #pubkey <device-public-key> @senz #time <timestamp> ^<device-name> <signature>
```
## Screenshots
<img height=250 width=200 src="https://res.cloudinary.com/datbvtyz6/image/upload/v1566387137/registration_chrmpk.png" />

<img height=250 width=200 src="https://res.cloudinary.com/datbvtyz6/image/upload/v1566387137/dashboard_ezwsud.png" />

<img height=250 width=200 src="https://res.cloudinary.com/datbvtyz6/image/upload/v1566387137/analyics_x19o4a.png" />

<img height=250 width=200 src="https://res.cloudinary.com/datbvtyz6/image/upload/v1566387136/profile_xgtjzn.png" />

<img height=250 width=200 src="https://res.cloudinary.com/datbvtyz6/image/upload/v1566387136/devices_jdjbsy.png" />

## Stuck ?
In case you are stuck feel free to contact us for solving your queries. <br>
Our gitter channel  [Channel](https://gitter.im/scorelab/senz)