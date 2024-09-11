# Online Dashboard

Solara simplifies the management of your brand configurations, enabling you to access and update them anytime, anywhere.

With Solara, all teams—beyond just technical ones—are empowered to take charge. For instance, customer success teams
often handle the onboarding of new brands, requiring them to customize configurations based on specific client needs,
such as theme colors. This process allows them to create tailored brand experiences that can be sent to clients for
approval or further adjustments.

Once finalized, the customer success team can easily hand off the brand assets to developers for onboarding across
other brands.

Our intuitive online dashboard ensures that teams can customize brands effortlessly, whenever and wherever they need.

le and edit the configurations as per your needs then export again.

You can select a JSON file containing brand configurations that were exported using Solara.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashb0ard.png?raw=true" alt="Online Dashboard" width="1000"/>
     <br/>
   </p>
   <br>

## Brands Options

Solara offers various optipns for managing the brands in online dashboard:

### JSON File

If you exported the brand before, you can upload the expxorted configurations JSON fi


### Brand Folder

Developers can upload the brand folder from `solara` directory.

### New Brand

Alternatively, you can start a new brand configuration.


# Brand Details

Upon selecting any option, a new sheet will ask for the brand details. Brand details include:

1. **Brand Key**: A unique string for the brand. All brand-specific commands depend on this key. It must start with at least a letter and contain no spaces. The configurations are located in a folder with that key.

2. **Brand Name**: Used for identifying the brand within Solara only. It can contain spaces, numbers, or any symbol, and it is not used in the product app.

    > It's important to note that the key and name are used exclusively within the Solara context and do not impact the final product. The actual brand configurations, including the name, are stored in the brand configuration files.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/online-dashboard-brand-details.png?raw=true" alt="Online Dashboard Brand Details" width="1000"/>
     <br/>
   </p>
   <br>
