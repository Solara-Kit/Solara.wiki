# Welcome to the Solara Wiki!

## Wiki Index

- **[Getting Started](#getting-started)**: Essential instructions to help you begin your journey with Solara.
- **[Brand Management](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Management)**: In-depth documentation for managing your brand effectively.
- **[Online Dashboard](https://github.com/Solara-Toolkit/Solara/wiki/Online-Dashboard)**: Comprehensive guidance on utilizing the online dashboard for managing brand configurations effectively.
- **[Brand Configuration](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Configuration)**: Detailed guidance on configuring your brand settings.
- **[Code Signing](https://github.com/Solara-Toolkit/Solara/wiki/Code-Signing)**: Comprehensive documentation on the code signing process for your brands.
- **[Advanced Topics](https://github.com/Solara-Toolkit/Solara/wiki/Advanced-Topics)**: Explore advanced features and configurations to enhance your Solara experience.

---

## Getting Started

To begin using Solara, follow these steps:

1. **Install the Gem**: See the [Installation](#installation) section below for details.

2. **Run the Initialization Command**:

   ```bash
   solara init
   ```

   > After executing this command, a new folder named `solara` will be created in the root of your project. For more details, refer to the [Brand Management](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Management) documentation.

3. **Access the Brand Dashboard**: The dashboard will open automatically after initialization. Update the brand configurations as needed, then click `Apply Changes`.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
     <br/>
   </p>
   <br>

   > Execute `solara dashboard` in your terminal to open the dashboard at anytime.

4. **Install the App**: Deploy the app on your target simulator or device.

---

## Installation

To install Solara, add the following line to your application's Gemfile:

```ruby
gem 'solara', '~> 0.2.0'
```

Then execute:

```bash
$ bundle install
```

Alternatively, you can install it directly using:

```bash
$ gem install solara
```

---

Explore the Wiki for more information on effectively using Solara! If you have any questions or need further assistance, feel free to reach out.