# Brand Management

## Onboard a New Brand

You can onboard a new brand either through

- [Solara Dashboard](#onbboard-with-solara-dashboard)
- [Terminal](#onbboard-with-terminal)

### Onbboard With Solara Dashboard

1. **Access Solara Dashboard**: Execute this command in the terminal at the root of your project.

    ```bash
        solara dashboard

    ```
2. **Add Brand**: Click **+ Add** button

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Brand Options" width="600"/>
     <br/>
   </p>
   <br>

3. **Brand Form**: Now enter the key and name of the new brand then click **Add Brand**

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/onboard_brand.png?raw=true" alt="Onboard Brand" width="600"/>
     <br/>
   </p>
   <br>

4. **Brand Settings**: now you can set the settings of the new brand in the **Brand Managment** page after clicking on
   the brand.

   <br>
   <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_management.png?raw=true" alt="Onboard Brand" width="600"/>
     <br/>
   </p>
   <br>

### Onbboard With Terminal

Execute the following command in terminal and follow the steps

```bash
    solara onboard
```

Alternatively, you can specify the brand details as follows

```bash
    solara onboard --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_KEY
```

or

```bash
    solara onboard -k YOUR_BRAND_KEY -n YOUR_BRAND_KEY
```

### Offboard a Brand

You can offboard a brand either through

- [Solara Dashboard](#offboard-with-solara-dashboard)
- [Terminal](#offboard-with-terminal)

### Offboard With Solara Dashboard

1. **Add Brand**: Click the overflow button (3 vertical dots)

    <br>
    <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Onboard Brand" width="600"/>
     <br/>
    </p>
    <br>

2. **Offboard Option**: Click on **Offboard** option.

    <br>
    <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Onboard Brand" width="600"/>
     <br/>
    </p>
    <br>

3. **Confirm Offboarding**: A dialog will ask for the confirmation, click confirm to proceed.

    <br>
    <p align="center">
     <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/confirm_offboard.png?raw=true" alt="Onboard Brand" width="600"/>
     <br/>
    </p>
    <br>

### Offboard With Terminal

Execute the following command in terminal and follow the steps

```bash
    solara offboard
```

Alternatively, you can specify the brand key as follows

```bash
    solara offboard --brand_key YOUR_BRAND_KEY
```

or

```bash
    solara offboard -k YOUR_BRAND_KEY
```

### Switch to a Brand

Switching is important

- If you need to move from a brand to another brand
- Or if you have upadted the brand configuration and need to apply the changes to the project.

You can onboard a new brand either through

- [Solara Dashboard](#switch-with-dashboard)
- [Terminal](#switch-with-terminal)

### Switch With Dashboard

Click on **Switch** button

<br>
<p align="center">
 <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brands_management.png?raw=true" alt="Onboard Brand" width="600"/>
 <br/>
</p>
<br>

> On changing the brand configurations through **Brand Management** page, **Apply Changes** button is displayed. This
> button is switching to the current brand behind the scenes

### Switch With Terminal

Execute the following command in terminal and follow the steps

```bash
    solara switch
```

Alternatively, you can specify the brand key as follows

```bash
    solara switch --brand_key YOUR_BRAND_KEY
```

or

```bash
    solara switch -k YOUR_BRAND_KEY
```

## Open Dashboard

### Brands Management Dashboard

Execute the following command

```bash
    solara dashboard
```

### A Brand Management Dashboard

Execute the following command

```bash
solara dashboard --brand_key YOUR_BRAND_KEY
```

or

```bash
    solara dashboard --k YOUR_BRAND_KEY
```

> The Dashboard is working on the local host with port **8000* by default. If you need to change the port you can add
`port` option `solara dashboard --port 8001` or `solara dashboard -p 8001`, you can select any port number as needed.

### Run Doctor

This powerful feature automatically detects issues in application or brand configurations, running health checks every
time you use Solara. This is nsuring
that your brands remain in optimal condition and reducing potential problems before they arise.

You can run **Doctor** either through

- [Solara Dashboard](#doctor-with-dashboard)
- [Terminal](#doctor-with-terminal)

### Doctor With Dashboard

Click **Doctor** option

<br>
    <p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/brand_options.png?raw=true" alt="Onboard Brand" width="600"/>
    <br/>
    </p>
<br>

### Doctor With Terminal

#### Running Doctor For All Brands

```bash
    solara doctor
```

#### Running Doctor For a Specific Brand

```bash
    solara doctor --brand_key YOUR_BRAND_KEY
```

or

```bash
    solara doctor -k YOUR_BRAND_KEY
```

---

## Global Options

- `--verbose` or `-v`: Run verbosely (default: false)

If you need to see all details of what Solar sis doing, you can add `--verbose` or `-v` option.

#### Switch without verbose

<br>
    <p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_false.png?raw=true" alt="Onboard Brand" width="600"/>
    <br/>
    </p>
<br>

#### Switch with verbose

<br>
    <p align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_true.png?raw=true" alt="Onboard Brand" width="600"/>
    <br/>
    </p>
<br>
