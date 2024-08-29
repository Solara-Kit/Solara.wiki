## Usage

Solara CLI provides several commands for managing brands and platforms:

### Initialize Solara

```bash
init --platform YOUR_PLATFORM --brand_key YOUR_BRAND_KEY  --brand_name YOUR_BRAND_NAME`
```

or

```bash
init -p YOUR_PLATFORM -k YOUR_BRAND_KEY -n YOUR_BRAND_NAME
```

**Options:**

- `--brand_key` or `-k`: Brand key (required)
- `--brand_name` or `-n`: Brand name (optional)
- `--platform` or `-p`: Platform (optional, will be auto-detected if not provided)

### Onboard a New Brand

```bash
solara onboard --brand_key YOUR_BRAND_KEY --brand_name YOUR_BRAND_KEY
```

or

```bash
solara onboard -k YOUR_BRAND_KEY -n YOUR_BRAND_KEY
```

### Offboard a Brand

```bash
solara offboard --brand_key YOUR_BRAND_KEY
```

or

```bash
solara offboard -k YOUR_BRAND_KEY
```

### Switch to a Brand

```bash
solara switch --brand_key YOUR_BRAND_KEY
```

or

```bash
solara switch -k YOUR_BRAND_KEY
```

### Open Dashboard

```bash
solara dashboard [--brand_key YOUR_BRAND_KEY] [--port PORT]
```

or

```bash
solara dashboard [-k YOUR_BRAND_KEY] [-p PORT]
```

### Run Doctor

```bash
solara doctor [--brand_key YOUR_BRAND_KEY]
```

or

```bash
solara doctor [-k YOUR_BRAND_KEY]
```

## Global Options

- `--verbose` or `-v`: Run verbosely (default: false)
