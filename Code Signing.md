# Code Signing

Solara automates code signing for you when you specify the signing details for each platform.

## Android Signing

You can set code signing details using one of the following methods:

- [Solara Dashboard](#android-signing-with-dashboard)
- [Config File](#android-signing-with-config-file)

### Android Signing With Dashboard

<p align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/android_signing.png?raw=true" alt="Android Signing Dashboard" width="1000"/>
</p>

### Android Signing With Config File

Open `android_signing.json` and set the configurations.

<br>
<p align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/diagram/android-sgining-file-structure-diagram.png" alt="Diagram" width="1000"/>
</p>
<br>

<!--
```
solara/
 └── brand/
     └── brands/
          ├── brands.json
          └── YOUR_BRAND_KEY/
                └── android/
                      └── android_signing.json
```
-->

## iOS Signing

You can set code signing details using one of the following methods:

- [Solara Dashboard](#ios-signing-with-dashboard)
- [Config File](#ios-signing-with-config-file)

### iOS Signing With Dashboard

<p align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/ios_signing.png?raw=true" alt="iOS Signing Dashboard" width="1000"/>
</p>

### iOS Signing With Config File

Open `ios_signing.json` and set the configurations.

<br>
<p align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/diagram/ios-sgining-file-structure-diagram.png?raw=true" alt="Diagram" width="1000"/>
</p>
<br>

<!--
```
solara/
 └── brand/
     └── brands/
          ├── brands.json
          └── YOUR_BRAND_KEY/
                └── ios/
                      └── ios_signing.json
```
-->

## Conclusion

With Solara, managing code signing for your applications is straightforward, whether you choose to use the dashboard or
configuration files. Make sure to set your details accurately to ensure a smooth signing process!