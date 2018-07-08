# Starting up the environment
* initial set up of the PCF Dev environment with 10 GB of memory
```bash
cf start dev -m 10000
```
* subsequent starts
```bash
cf start dev
```

# Shutting down the environment
```bash
cf stop dev
```

# Destroy the environment
```bash
cf destroy dev
```

# Console
URL:  https://apps.local.pcfdev.io/