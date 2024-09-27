Here's an improved version of your markdown:

# Online Dashboard

The [Solara Online Dashboard](https://solara-kit.github.io/Solara/brand/brand.html?source=remote) simplifies the management of your brand configurations, allowing you to access and update them anytime, anywhere.

With Solara, all teams—beyond just technical ones—are empowered to take charge. For instance, customer success teams often handle the onboarding of new brands, customizing configurations based on specific client needs like theme colors. This process enables them to create tailored brand experiences that can be sent to clients for approval or further adjustments.

Once finalized, the customer success team can easily hand off the brand assets to developers for onboarding across other brands.

Our intuitive online dashboard ensures that teams can customize brands effortlessly, whenever and wherever they need.

<div align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashboard.png?raw=true" alt="Online Dashboard" width="1000"/>
</div>

## Table of Contents

1. [Brands Options](#brands-options)
   - [JSON File](#json-file)
   - [Brand Folder](#brand-folder)
   - [New Brand](#new-brand)
2. [Brand Details](#brand-details)

## Brands Options

Solara offers various options for managing brands in the online dashboard:

### JSON File

You can upload an exported JSON file containing your brand configurations.

### Brand Folder

Developers can upload the brand folder from the `solara` directory.

### New Brand

Alternatively, you can create a new brand configuration from scratch.

## Brand Details

Upon selecting any option, a new sheet will prompt you for the brand details. The details include:

1. **Brand Key**: A unique identifier for the brand. All brand-specific commands depend on this key. It must start with a letter and cannot contain spaces. Configurations are stored in a folder named after this key.

2. **Brand Name**: Used for identifying the brand within Solara only. It can include spaces, numbers, or symbols and does not affect the product app.

   > Note: The key and name are used exclusively within the Solara context and do not impact the final product. Actual brand configurations, including the name, are stored in the brand configuration files.

<div align="center">
  <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashboard-brand-details.png?raw=true" alt="Online Dashboard Brand Details" width="1000"/>
</div>