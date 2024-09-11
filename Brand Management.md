# Brand Management

## Index

- [Accessing the Dashboard](#accessing-the-dashboard)
    - [Brands Management Dashboard](#brands-management-dashboard)
    - [A Specific Brand Management Dashboard](#a-specific-brand-management-dashboard)
- [Checking Solara Status](#checking-solara-status)
- [Onboarding a New Brand](#onboarding-a-new-brand)
    - [Onboard With Solara Dashboard](#onboard-with-solara-dashboard)
    - [Onboard With Terminal](#onboard-with-terminal)
- [Cloning a Brand](#cloning-a-brand)
    - [Clone With Solara Dashboard](#clone-with-solara-dashboard)
    - [Clone With Terminal](#clone-with-terminal)
- [Offboarding a Brand](#offboarding-a-brand)
    - [Offboard With Solara Dashboard](#offboard-with-solara-dashboard)
    - [Offboard With Terminal](#offboard-with-terminal)
- [Switching Brands](#switching-brands)
    - [Switch With Dashboard](#switch-with-dashboard)
    - [Switch With Terminal](#switch-with-terminal)
- [Doctor](#doctor)
    - [Doctor With Dashboard](#doctor-with-dashboard)
    - [Doctor With Terminal](#doctor-with-terminal)
- [Terminal Aliases](#terminal-aliases)
    - [Aliases With Dashboard](#aliases-with-dashboard)
    - [Aliases With README.md](#aliases-with-readmemd)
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

- [Solara Dashboard](#onboard-with-solara-dashboard)
- [Terminal](#onboard-with-terminal)

### Onboard With Solara Dashboard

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

### Onboard With Terminal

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

## Cloning a Brand

Cloning a brand during the onboarding process is standard, with the exception that you need to specify an existing brand key to replicate its configurations.

You can clone a brand using one of the following methods:

- [Solara Dashboard](#clone-with-solara-dashboard)
- [Terminal](#clone-with-terminal)

### Clone With Solara Dashboard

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

### Clone With Terminal

Execute the following command in your terminal and follow the prompts:

```bash
solara onboard -c YOUR_BRAND_KEY
```

Alternatively, specify brand details directly:

```bash
solara --clone YOUR_BRAND_KEY onboard --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_NAME
```

or

```bash
solara -c YOUR_BRAND_KEY onboard -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

---

## Offboarding a Brand

You can offboard a brand using one of the following methods:

- [Solara Dashboard](#offboard-with-solara-dashboard)
- [Terminal](#offboard-with-terminal)

### Offboard With Solara Dashboard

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

### Offboard With Terminal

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

## Switching Brands

Switching is essential when:

- Moving between brands
- Updating brand configurations to apply changes

You can switch brands using one of the following methods:

- [Solara Dashboard](#switch-with-dashboard)
- [Terminal](#switch-with-terminal)

### Switch With Dashboard

Click the **Switch** button.

<br>
<p align="center">
 <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
</p>
<br>

> After changing brand configurations on the **Brand Management** page, the **Apply Changes** button will appear,
> facilitating the switch to the current brand to apply the new changes.

### Switch With Terminal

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

## Doctor

This feature automatically detects issues in application or brand configurations, performing health checks to ensure optimal conditions.

You can run **Doctor** using one of the following methods:

- [Solara Dashboard](#doctor-with-dashboard)
- [Terminal](#doctor-with-terminal)

### Doctor With Dashboard

Click the **Doctor** option.

<br>
<p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
</p>
<br>

### Doctor With Terminal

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

- [Solara Dashboard](#aliases-with-dashboard)
- [README.md](#aliases-with-readmemd)

### Aliases With Dashboard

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

### Aliases With README.md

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