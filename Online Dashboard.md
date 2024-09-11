# Online Dashboard

Solara simplifies the management of your brand configurations, enabling you to access and update them anytime, anywhere.

With Solara, all teams—beyond just technical ones—are empowered to take charge. For instance, customer success teams often handle the onboarding of new brands, requiring them to customize configurations based on specific client needs, such as theme colors. This process allows them to create tailored brand experiences that can be sent to clients for approval or further adjustments.

Once finalized, the customer success team can easily hand off the brand assets to developers for onboarding across other brands.

Our intuitive online dashboard ensures that teams can customize brands effortlessly, whenever and wherever they need.

You can select a JSON file containing brand configurations that were exported using Solara.

<p align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashb0ard.png?raw=true" alt="Online Dashboard" width="1300"/>
  <br/>
</p>

## Index

1. [Brands Options](#brands-options)
   - [JSON File](#json-file)
   - [Brand Folder](#brand-folder)
   - [New Brand](#new-brand)
2. [Brand Details](#brand-details)

## Brands Options

Solara offers various options for managing the brands in the online dashboard:

### JSON File

If you exported the brand before, you can upload the exported configurations JSON file.

### Brand Folder

Developers can upload the brand folder from the `solara` directory.

### New Brand

Alternatively, you can start a new brand configuration.

## Brand Details

Upon selecting any option, a new sheet will ask for the brand details. Brand details include:

1. **Brand Key**: A unique string for the brand. All brand-specific commands depend on this key. It must start with at least a letter and contain no spaces. The configurations are located in a folder with that key.

2. **Brand Name**: Used for identifying the brand within Solara only. It can contain spaces, numbers, or any symbol, and it is not used in the product app.

   > It's important to note that the key and name are used exclusively within the Solara context and do not impact the final product. The actual brand configurations, including the name, are stored in the brand configuration files.

<p align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashboard-brand-details.png?raw=true" alt="Online Dashboard Brand Details" width="1000"/>
  <br/>
</p>