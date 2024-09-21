# Welcome to the Solara Wiki!

## Table of Contents

- **[Getting Started](#getting-started)**: Essential instructions to kickstart your journey with Solara.
- **[Brand Management](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Management)**: Comprehensive documentation on effective brand management.
- **[Brand Configuration](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Configuration)**: In-depth instructions for configuring your brand settings.
- **[Online Dashboard](https://github.com/Solara-Toolkit/Solara/wiki/Online-Dashboard)**: Detailed guidance on using the online dashboard for brand configurations.
- **[Code Signing](https://github.com/Solara-Toolkit/Solara/wiki/Code-Signing)**: Complete documentation on the code signing process for your brands.
- **[Advanced Topics](https://github.com/Solara-Toolkit/Solara/wiki/Advanced-Topics)**: Discover advanced features and configurations to enhance your Solara experience.

---

## Getting Started

Follow these steps to begin using Solara:

1. **Install the Gem**: Refer to the [Installation](#installation) section below for detailed instructions.

2. **Run the Initialization Command**:

   ```bash
   solara init
   ```

   > This command creates 2 new folders named `solara` and `.solara` in the root of your project. For more details, see the [Brand Management](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Management) documentation.

3. **Access the Brand Dashboard**: The dashboard opens automatically after initialization. Update your brand configurations as necessary, and click `Apply Changes`.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
     <br/>
   </p>
   <br>

   > You can also access the dashboard at any time by executing `solara dashboard` in your terminal. Please refer to [Brand Management](https://github.com/Solara-Toolkit/Solara/wiki/Brand-Management) for detailed instructions.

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

## Need Help?

Explore the Wiki for more information on effectively using Solara! If you have any questions or need further assistance, feel free to reach out. We're here to help!