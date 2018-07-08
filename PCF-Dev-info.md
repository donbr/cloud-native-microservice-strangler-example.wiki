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

# Application URLs
* PCF Console:  https://apps.local.pcfdev.io/
* Eureka:  http://discovery-service.local.pcfdev.io/
* Profile Web App:  http://profile-web.local.pcfdev.io/
* Legacy
  * Customer Service:  http://customer-service.local.pcfdev.io/v1/customers/user