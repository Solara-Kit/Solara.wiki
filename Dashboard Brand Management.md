# Dashboard Brand Management

# Table of Contents

- [Accessing the Dashboard](#accessing-the-dashboard)
  - [Online Dashboard](#online-dashboard)
  - [Local Dashboard](#local-dashboard)
  - [Accessing a Specific Brand Management Dashboard](#accessing-a-specific-brand-management-dashboard)
- [Onboarding a New Brand](#onboarding-a-new-brand)
- [Switching Brands](#switching-brands)
- [Cloning a Brand](#cloning-a-brand)
- [Exporting a Brand](#exporting-a-brand)
- [Importing a Brand](#importing-a-brand)
- [Offboarding a Brand](#offboarding-a-brand)
- [Running the Doctor](#running-the-doctor)
- [Terminal Aliases](#terminal-aliases)

## Accessing the Dashboard

### Online Dashboard

To open the online dashboard, visit
the [Solara Online Dashboard](https://solara-kit.github.io/Solara/brand/brand.html?source=remote). For full details,
refer to the [Online Dashboard documentation](https://github.com/Solara-Toolkit/Solara/wiki/Online-Dashboard).

### Local Dashboard

To access the local dashboard, run the following command in your terminal:

```bash
solara dashboard
```

> **Note:** Execute terminal commands at the root of your project.

### Accessing a Specific Brand Management Dashboard

To open the dashboard for a specific brand, use:

```bash
solara dashboard --brand_key YOUR_BRAND_KEY
```

or

```bash
solara dashboard --k YOUR_BRAND_KEY
```

> The dashboard runs on `localhost` at port **8000** by default. To change the port, use:

```bash
solara dashboard --port 8001
```

or

```bash
solara dashboard -p 8001
```

---

## Onboarding a New Brand

1. **Access the Solara Dashboard**: Follow the steps in [Accessing the Dashboard](#accessing-the-dashboard).

2. **Onboard Brand**: Click the **+ Add** button.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

3. **Fill Out Brand Form**: Enter the key and name of the new brand, then click **Onboard Brand**.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/onboard_brand.png?raw=true" alt="Onboard Brand" width="1000"/>
   </p>
   <br>

4. **Configure Brand Settings**: Click on the brand to configure its settings on the **Brand Management** page.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
   </p>
   <br>

---

## Switching Brands

To switch to a different brand, click the **Switch** button.

<br>
<p align="center">
 <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
</p>
<br>

> After modifying brand configurations on the **Brand Management** page, the **Apply Changes** button will appear to
> facilitate the switch.

---

## Cloning a Brand

1. **Open Brand Options**: Click the overflow button (three vertical dots).

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brands Management" width="1000"/>
   </p>
   <br>

2. **Select Clone**: Click the **Clone** option.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
   </p>
   <br>

3. **Fill Out Brand Form**: Enter the key and name for the new brand, then click **Onboard Brand**.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/onboard_brand.png?raw=true" alt="Onboard Brand" width="1000"/>
   </p>
   <br>

4. **Configure New Brand Settings**: Click on the brand to adjust its settings on the **Brand Management** page.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
   </p>
   <br>

---

## Exporting a Brand

To export a brand, click the export button as shown below:

<p align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Brand Management" width="1000"/>
</p>

---

## Importing a Brand

To import a brand, visit
the [Solara Online Dashboard](https://solara-kit.github.io/Solara/brand/brand.html?source=remote). For detailed
instructions, refer to the [Online Dashboard Wiki](https://github.com/Solara-Toolkit/Solara/wiki/Online-Dashboard).

---

## Offboarding a Brand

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

---

## Running the Doctor

To perform a health check, click the **Doctor** option.

<br>
<p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Brand Options" width="1000"/>
</p>
<br>

> Additionally, the doctor is executed each time you open the dashboard or make a new change. To access the results, please click the button at the bottom right of the screen.

---

## Terminal Aliases

Terminal aliases provide shortcut access to common and brand-specific commands. To view them:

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
