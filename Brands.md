The Solara approach focuses on organizing all dynamic configurations for each brand within a dedicated folder named
after the brand's key. Upon initialization, Solara transfers these configurations into artifacts folders, which are then
utilized by the target codebase. This method ensures efficient management and easy access to brand-specific settings.

The artifacts folders play a crucial role in this approach as they are Git-ignored. By keeping these folders out of
version control, we can switch between brands without altering the Git status. This helps avoid conflicts, especially in
team environments with multiple developers, ensuring a smoother collaborative workflow.

After initialization using the `solara init` command, a `solara` folder is created in the project's root directory.
Below is the file structure for each platform:

### Android File Structure

```
solara/
  └── brands/
      ├── brands.json
      ├── current_brand.json
      └── brand1/
             ├── assets/
             ├── brand_config.json
             ├── ios_config.json
             ├── signing.json
             └── theme.json
```

### Common Configurations

- **`brands.json`**: Holds the list of the onboarded brands. It's used internally by Solara.

```json
{
    "brands": [
        {
            "name": "Brand 1",
            "key": "brand1"
        },
        {
            "name": "Brand 2",
            "key": "brand2"
        }
    ]
}
```

- **`current_brand.json`**: Holds the current switched brand. It's used internally by Solara.


- **`theme.json`**: Defines brand colors.

  ```json
  {
    "light": {
      "primary_color": "0xFF2196F3"
    },
    "dark": {
      "primary_color": "0xFF1976D2"
    },
    "shared": {
      "error_color": "0xFFFF0000"
    }
  }
  ```

- **`brand_config.json`**: Holds the configurations for the brand. The content of this file is moved to and
  auto-generated file when switching brands. Basic configurations like `PRODUCT_NAME` are auto-added during generation.

> The generated file based on the platform:
> `BrandConfig.swift` for iOS
> `BrandConfig.kt` for Android
> `brand_condifg.dart` for Flutter. The class name is `BandConfig`.

### iOS Brand Configurations

- **`assets`**: Holds the iOS assets, including `AppIcon.appiconset`, `LaunchImage.imageset`, etc. All contents of this
  folder are copied to the iOS `Assets` folder when switching brands.

- **`ios_config.json`**: Holds the basic configuration for the iOS app.

  ```json
  {
    "PRODUCT_NAME": "",
    "PRODUCT_BUNDLE_IDENTIFIER": "",
    "MARKETING_VERSION": "1.0.0",
    "BUNDLE_VERSION": "1",
    "APL_MRCH_ID": ""
  }
  ```

---

### Android Brand Configurations

```
solara/
  └── brands/
      ├── brands.json
      ├── current_brand.json
      └── brand1/
            ├── assets/
            ├── res/
            ├── android_config.json
            ├── brand_config.json
            ├── signing.json
            └── theme.json
```

- **`assets`**: Holds the Android assets, etc. All contents of this folder are copied to the Android's `src/main/assets`
  folder when switching brands.

- **`res`**: Holds the resources of Android. The resources may have any resource like `mipmap`, `drawable`, or any
  resource.

- **`android_config.json`**: Holds the basic configuration for the iOS app.

```json
{
    "brandName": "",
    "packageName": "",
    "versionName": "1.0.0",
    "versionCode": "1",
    "sourceSets": [
    ]
}
```

- **`signing.json`**: Holds the configuration for code signing.

```json
{
    "storeFile": "",
    "keyAlias": "",
    "storePassword": "",
    "keyPassword": ""
}
```

### Flutter Brand Configurations

```
solara/
 └── brands/
      ├── current_brand.json
      ├── brands.json
      └── brand1/
            ├── android/
            │   ├── assets/
            │   ├── res/
            │   ├── android_config.json
            │   ├── brand_config.json
            │   ├── signing.json
            │   └── theme.json
            │
            ├── ios/
            │   ├── assets/
            │   ├── brand_config.json
            │   ├── ios_config.json
            │   ├── signing.json
            │   ├── theme.json
            │   └── ViewController.swift
            │
            └── shared/
                ├── assets/
                ├── brand_config.json
                └── theme.json
```

- **`shared/`**: Holds the shared configuration between the iOS and Android platforms.

- **`assets`**: Holds the Flutter assets, etc. All contents of this folder are copied to the Flutter's `/assets`
  folder when switching brands.
