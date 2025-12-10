# tsdown + Yarn PnP Bug Reproduction

## Bug Description

tsdown fails to load config files when used with Yarn Berry (PnP mode).

## Error

```
ℹ tsdown v0.17.2 powered by rolldown v1.0.0-beta.53
ERROR  TypeError [ERR_INVALID_RETURN_PROPERTY_VALUE]: Expected a string, an ArrayBuffer, or a TypedArray to be returned for the "source" from the "load" hook but got undefined.
```

## Steps to Reproduce

1. Install dependencies:

```bash
yarn install
```

2. Run build:

```bash
yarn build
```

**Expected**: Build succeeds
**Actual**: ERR_INVALID_RETURN_PROPERTY_VALUE error

## Workaround

Remove the config file and use CLI arguments:

```bash
rm tsdown.config.ts
yarn build:workaround
```

## Environment

- tsdown: 0.17.2
- Node.js: 22.x
- Yarn: 4.x (PnP mode)
