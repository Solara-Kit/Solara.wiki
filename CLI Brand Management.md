# CLI Brand Management (Terminal)

## Table of Contents

- [Checking Solara Status](#checking-solara-status)
- [Onboarding a New Brand](#onboarding-a-new-brand)
- [Switching Brands](#switching-brands)
- [Cloning a Brand](#cloning-a-brand)
- [Exporting a Brand](#exporting-a-brand)
- [Importing a Brand](#importing-a-brand)
- [Offboarding a Brand](#offboarding-a-brand)
- [Running Doctor](#running-doctor)
- [Global Options](#global-options)

---

## Checking Solara Status

To check the current status of Solara, run the following command in your terminal:

```bash
solara status
```

You should see output similar to the example below:

<div align="center">
  <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/dashboard/solara_status.png?raw=true" alt="Solara Status" width="1000"/>
</div>

---

## Onboarding a New Brand

To onboard a new brand, execute the following command and follow the prompts:

```bash
solara onboard
```

Alternatively, you can specify brand details directly:

```bash
solara onboard --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_NAME
```

Or use the shorthand version:

```bash
solara onboard -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

---

## Switching Brands

To switch brands, run the command and follow the prompts:

```bash
solara switch
```

You can also specify the brand key directly:

```bash
solara switch --brand_key YOUR_BRAND_KEY
```

Or use the shorthand:

```bash
solara switch -k YOUR_BRAND_KEY
```

---

## Cloning a Brand

To clone a brand, execute the command and follow the prompts:

```bash
solara onboard -c YOUR_BRAND_KEY
```

Alternatively, specify brand details directly:

```bash
solara onboard --clone YOUR_BRAND_KEY_TO_CLONE --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_NAME
```

Or use the shorthand:

```bash
solara onboard -c YOUR_BRAND_KEY_TO_CLONE -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

---

## Exporting a Brand

To export brands via the terminal, use the following command:

```bash
solara export -k brand1 brand2 brand3 -d /path/to/export
```

You can also use this alternative command:

```bash
solara export --brand_keys brand1 brand2 brand3 --directory /path/to/export
```

---

## Importing a Brand

To import brands, execute the following command:

```bash
solara import -c /path/to/brand1-solara-configurations.json /path/to/brand2-solara-configurations.json
```

Alternatively, use this command:

```bash
solara import --configurations /path/to/brand1-solara-configurations.json /path/to/brand2-solara-configurations.json
```

---

## Offboarding a Brand

To offboard a brand, run the command and follow the prompts:

```bash
solara offboard
```

Alternatively, specify the brand key directly:

```bash
solara offboard --brand_key YOUR_BRAND_KEY
```

Or use the shorthand:

```bash
solara offboard -k YOUR_BRAND_KEY
```

---

## Running Doctor

### For All Brands

```bash
solara doctor
```

### For a Specific Brand

```bash
solara doctor --brand_key YOUR_BRAND_KEY
```

Or use the shorthand:

```bash
solara doctor -k YOUR_BRAND_KEY
```

---

## Global Options

- `--verbose` or `-v`: Run in verbose mode (default: false). To see detailed output, include this option.

### Example: Switch Without Verbose

<div align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_false.png?raw=true" alt="Switch Verbose False" width="1000"/>
</div>

### Example: Switch With Verbose

<div align="center">
    <img src="https://github.com/Solara-Toolkit/Solara/blob/main/etc/screenshots/terminal/switch_verbose_true.png?raw=true" alt="Switch Verbose True" width="1000"/>
</div>
