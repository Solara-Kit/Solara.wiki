# Brand Management

## Index

- [Accessing the Dashboard](#accessing-the-dashboard)
    - [Brands Management Dashboard](#brands-management-dashboard)
    - [A Specific Brand Management Dashboard](#a-specific-brand-management-dashboard)
- [Checking Solara Status](#checking-solara-status)
- [Onboarding a New Brand](#onboarding-a-new-brand)
    - [Onboard Using Solara Dashboard](#onboard-using-solara-dashboard)
    - [Onboard Using Terminal](#onboard-using-terminal)
- [Switching Brands](#switching-brands)
    - [Switch Using Dashboard](#switch-using-dashboard)
    - [Switch Using Terminal](#switch-using-terminal)
- [Cloning a Brand](#cloning-a-brand)
    - [Clone Using Solara Dashboard](#clone-using-solara-dashboard)
    - [Clone Using Terminal](#clone-using-terminal)
- [Export Brand](#export-brand)
    - [Export Using Solara Dashboard](#export-using-solara-dashboard)
    - [Export Using Terminal](#export-using-terminal)
    - [Clone Using Terminal](#clone-using-terminal)
- [Import Brand](#import-brand)
    - [Import Using Solara Dashboard](#import-using-solara-dashboard)
    - [Import Using Terminal](#import-using-terminal)
- [Offboarding a Brand](#offboarding-a-brand)
    - [Offboard Using Solara Dashboard](#offboard-using-solara-dashboard)
    - [Offboard Using Terminal](#offboard-using-terminal)
- [Doctor](#doctor)
    - [Doctor Using Dashboard](#doctor-using-dashboard)
    - [Doctor Using Terminal](#doctor-using-terminal)
- [Terminal Aliases](#terminal-aliases)
    - [Aliases Using Dashboard](#aliases-using-dashboard)
    - [Aliases Using README.md](#aliases-using-readmemd)
- [Global Options](#global-options)

---

## Accessing the Dashboard

### Brands Management Dashboard

Run the following command:

```bash
solara dashboard
```

### A Specific Brand Management Dashboard

Run the following command:

```bash
solara dashboard --brand_key YOUR_BRAND_KEY
```

or

```bash
solara dashboard --k YOUR_BRAND_KEY
```

> The dashboard operates on localhost at port **8000** by default. To change the port, use the `--port` option:

```bash
solara dashboard --port 8001
```

or

```bash
solara dashboard -p 8001
```

---

## Checking Solara Status

To check the current status of Solara, run the following command in your terminal:

```bash
solara status
```

You should see output similar to the example below:

   <br>
<div align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/solara_status.png?raw=true" alt="Solara Status" width="1000"/>
</div>
   <br>

---

## Onboarding a New Brand

You can onboard a new brand using one of the following methods:

- [Solara Dashboard](#onboard-using-solara-dashboard)
- [Terminal](#onboard-using-terminal)

### Onboard Using Solara Dashboard

1. **Access Solara Dashboard**: Run the following command in your terminal at the root of your project:

    ```bash
    solara dashboard
    ```

2. **Onboard Brand**: Click the **+ Add** button.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

3. **Brand Form**: Enter the key and name of the new brand, then click **Onboard Brand**.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/onboard_brand.png?raw=true" alt="Onboard Brand" width="1000"/>
   </p>
   <br>

4. **Brand Settings**: Configure the new brand settings on the **Brand Management** page by clicking on the brand.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
   </p>
   <br>

### Onboard Using Terminal

Execute the following command in your terminal and follow the prompts:

```bash
solara onboard
```

Alternatively, specify brand details directly:

```bash
solara onboard --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_NAME
```

or

```bash
solara onboard -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

---

## Switching Brands

Switching is essential when:

- Moving between brands
- Updating brand configurations to apply changes

You can switch brands using one of the following methods:

- [Solara Dashboard](#switch-using-dashboard)
- [Terminal](#switch-using-terminal)

### Switch Using Dashboard

Click the **Switch** button.

<br>
<p align="center">
 <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
</p>
<br>

> After changing brand configurations on the **Brand Management** page, the **Apply Changes** button will appear,
> facilitating the switch to the current brand to apply the new changes.

### Switch Using Terminal

Execute the following command in your terminal and follow the prompts:

```bash
solara switch
```

Alternatively, specify the brand key:

```bash
solara switch --brand_key YOUR_BRAND_KEY
```

or

```bash
solara switch -k YOUR_BRAND_KEY
```

---

## Cloning a Brand

Cloning a brand during the onboarding process is standard, with the exception that you need to specify an existing brand
key to replicate its configurations.

You can clone a brand using one of the following methods:

- [Solara Dashboard](#clone-using-solara-dashboard)
- [Terminal](#clone-using-terminal)

### Clone Using Solara Dashboard

1. **Open Brand Options**: Click the overflow button (three vertical dots).

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

2. **Access Solara Dashboard**: Run the following command in your terminal at the root of your project:

    ```bash
    solara dashboard
    ```

3. **Select Clone**: Click the **Clone** option.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
   </p>
   <br>

4. **Brand Form**: Enter the key and name of the new brand, then click **Onboard Brand**.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/onboard_brand.png?raw=true" alt="Onboard Brand" width="1000"/>
   </p>
   <br>

5. **Brand Settings**: Configure the new brand settings on the **Brand Management** page by clicking on the brand.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
   </p>
   <br>

### Clone Using Terminal

Execute the following command in your terminal and follow the prompts:

```bash
solara onboard -c YOUR_BRAND_KEY
```

Alternatively, specify brand details directly:

```bash
solara onboard --clone YOUR_BRAND_KEY_TO_CLONE --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_NAME
```

or

```bash
solara onboard -c YOUR_BRAND_KEY_TO_CLONE -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

---

# Export Brand

Solara offers export functiontionality to be able to share the brand with team memebrs. Exporting will create a new JSON
file for the selected brand.

You can export a brand using one of the following methods:

- [Solara Dashboard](#export-using-solara-dashboard)
- [Terminal](#export-using-terminal)

### Export Using Solara Dashboard

To export using the Solara Dashboard, simply click the export button like below:

<p align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
</p>

### Export Using Terminal

To export via the terminal, execute the following command:

```bash
solara export -k brand1 brand2 brand3 -d /path/to/export
```

Alternatively, you can use this command:

```bash
solara export --brand_keys brand1 brand2 brand3 --directory /path/to/export
```

# Import Brand

You can import a brand using one of the following methods:

- [Solara Dashboard](#import-using-solara-dashboard)
- [Terminal](#import-using-terminal)

### Import Using Solara Dashboard

To import a brand, visit
the [Solara Online Dashboard](https://solara-kit.github.io/Solara/brand/brand.html?source=remote). For detailed
instructions, refer to the [Online Dashboard Wiki](https://github.com/Solara-Toolkit/Solara/wiki/Online-Dashboard).

### Import Using Terminal

To import via the terminal, execute the following command:

```bash
solara import -c /path/to/brand1-solara-configurations.json /path/to/brand2-solara-configurations.json
```

Alternatively, you can use this command:

```bash
solara export --configurations /path/to/brand1-solara-configurations.json /path/to/brand2-solara-configurations.json
```

---

## Offboarding a Brand

You can offboard a brand using one of the following methods:

- [Solara Dashboard](#offboard-using-solara-dashboard)
- [Terminal](#offboard-using-terminal)

### Offboard Using Solara Dashboard

1. **Open Brand Options**: Click the overflow button (three vertical dots).

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

2. **Select Offboard**: Click the **Offboard** option.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
   </p>
   <br>

3. **Confirm Offboarding**: A confirmation dialog will appear; click **Confirm** to proceed.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/confirm_offboard.png?raw=true" alt="Confirm Offboard" width="1000"/>
   </p>
   <br>

### Offboard Using Terminal

Execute the following command in your terminal and follow the prompts:

```bash
solara offboard
```

Alternatively, specify the brand key directly:

```bash
solara offboard --brand_key YOUR_BRAND_KEY
```

or

```bash
solara offboard -k YOUR_BRAND_KEY
```

---

## Doctor

This feature automatically detects issues in application or brand configurations, performing health checks to ensure
optimal conditions.

You can run **Doctor** using one of the following methods:

- [Solara Dashboard](#doctor-using-dashboard)
- [Terminal](#doctor-using-terminal)

### Doctor Using Dashboard

Click the **Doctor** option.

<br>
<p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
</p>
<br>

### Doctor Using Terminal

#### Running Doctor for All Brands

```bash
solara doctor
```

#### Running Doctor for a Specific Brand

```bash
solara doctor --brand_key YOUR_BRAND_KEY
```

or

```bash
solara doctor -k YOUR_BRAND_KEY
```

---

## Terminal Aliases

For easy CLI usage, Solara generates terminal aliases for Solara commands.

You can browse **Terminal Aliases** using one of the following methods:

- [Solara Dashboard](#aliases-using-dashboard)
- [README.md](#aliases-using-readmemd)

### Aliases Using Dashboard

1. **Open Brand Options**: Click the overflow button (three vertical dots).

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

2. **Select Terminal Aliases**: Click the **Terminal Aliases** option.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/terminal_aliases.png?raw=true" alt="Terminal Aliases" width="1000"/>
   </p>
   <br>

### Aliases Using README.md

Navigate to `/solara/.solara/aliases/README.md` and you'll find all available aliases. For example:

```markdown
# Aliases

This document provides an overview of all available aliases.

## Common Aliases

- `solara_dashboard`
- `solara_doctor`

## brand1

- `solara_offboard_brand1`
- `solara_switch_brand1`
- `solara_doctor_brand1`
- `solara_dashboard_brand1`
```

> `.solara/` may be hidden. To show, use `Command + Shift + .` (for Mac) or `Ctrl + H` (for Linux).

---

## Global Options

- `--verbose` or `-v`: Run in verbose mode (default: false). To see detailed output, include this option.

### Example: Switch Without Verbose

<br>
<p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_false.png?raw=true" alt="Switch Verbose False" width="1000"/>
</p>
<br>

### Example: Switch With Verbose

<br>
<p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_true.png?raw=true" alt="Switch Verbose True" width="1000"/>
</p>
<br>