# Welcome to the Solara Wiki!

[![Gem Version](https://badge.fury.io/rb/solara.svg)](https://badge.fury.io/rb/solara)
![Version](https://img.shields.io/badge/ruby-3.0.0-blue)

## Table of Contents

- **[Getting Started](#getting-started)**: Essential instructions to kickstart your journey with Solara.
- **[Brand Management](https://github.com/Solara-Kit/Solara/wiki/Brand-Management)**: Comprehensive documentation on effective brand management.
- **[Brands Overview](https://github.com/Solara-Kit/Solara/wiki/Brands-Overview)**: In-depth guide for understanding the Solara brands.
- **[Online Dashboard](https://github.com/Solara-Kit/Solara/wiki/Online-Dashboard)**: Detailed guidance on using the online dashboard for brand configurations.
- **[Code Signing](https://github.com/Solara-Kit/Solara/wiki/Code-Signing)**: Complete documentation on the code signing process for your brands.
- **[Advanced Topics](https://github.com/Solara-Kit/Solara/wiki/Advanced-Topics)**: Discover advanced features and configurations to enhance your Solara experience.
- **[Solara Development](https://github.com/Solara-Kit/Solara/wiki/Solara-Development)**: Detailed guidance on developing Solara.

---

## Getting Started

Follow these steps to begin using Solara:

1. **Install the Gem**: Refer to the [Installation](#installation) section below for detailed instructions.

2. **Run the Initialization Command**:

   ```bash
   solara init
   ```

   > This command creates two folders: `solara` and `.solara` in the root of your project. For more details, see the [Brand Management](https://github.com/Solara-Kit/Solara/wiki/Brand-Management) documentation.

3. **Access the Brand Dashboard**: The dashboard opens automatically after initialization. Update your brand configurations as necessary and click `Apply Changes`.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Kit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
     <br/>
   </p>
   <br>

   > You can also access the dashboard at any time by executing `solara dashboard` in your terminal. For detailed instructions, please refer to [Brand Management](https://github.com/Solara-Kit/Solara/wiki/Brand-Management).

4. **Install the App**: Deploy the app on your target simulator or device.

---

### Ruby Installation

Before installing Solara, ensure you have Ruby installed. The minimum required version is **3.0.0**.

#### macOS

1. **Using Homebrew**:
   If you have Homebrew installed, you can easily install Ruby with:
   ```bash
   brew install ruby
   ```

2. **Using rbenv** (recommended for version management):
   ```bash
   brew install rbenv
   rbenv install 3.0.0
   rbenv global 3.0.0
   ```

#### Linux

1. **Using APT (Debian/Ubuntu)**:
   ```bash
   sudo apt update
   sudo apt install ruby3.0
   ```

2. **Using rbenv** (recommended):
   ```bash
   curl -fsSL https://github.com/rbenv/rbenv-installer/raw/main/bin/rbenv-installer | bash
   exec $SHELL
   rbenv install 3.0.0
   rbenv global 3.0.0
   ```

#### Windows

1. **Using RubyInstaller**:
   Download and install RubyInstaller from the [RubyInstaller website](https://rubyinstaller.org/). Make sure to select the version that is `3.0.0` or higher.

2. **Using WSL (Windows Subsystem for Linux)**:
   If you prefer a Unix-like environment, you can install WSL and follow the [Linux](#linux) instructions above.

### Solara Installation

To install **Solara**, add the following line to your application's Gemfile:

```text
gem 'solara', 'x.y.z'
```

Make sure to replace `x.y.z` with the latest version number shown in the badge below:

[![Gem Version](https://badge.fury.io/rb/solara.svg)](https://badge.fury.io/rb/solara)

Your Gemfile should look like this, incorporating the actual version:

```text
source 'https://rubygems.org'

gem 'solara', '~> 1.2.3'
# Add any other dependencies
```

Then execute the following [Bundler](https://bundler.io/) command in your terminal:

```bash
bundle install
```

Alternatively, you can install it directly using:

```bash
gem install solara
```

#### Need Help?Explore the Wiki for more information on effectively using Solara! If you have any questions or need further assistance, feel free to reach out. We're here to help!