# Starting up the environment
* initial set up of the PCF Dev environment with 10 GB of memory
```bash
cf dev start -m 10000
```
* subsequent starts
```bash
cf dev start
```

# Login to Cloud Foundry
```bash
cf login -a https://api.local.pcfdev.io --skip-ssl-validation
```

# Shutting down the environment
```bash
cf dev stop
```

# Destroy the environment
```bash
cf dev destroy
```

# Application URLs
* PCF Console:  https://apps.local.pcfdev.io/
* Eureka:  http://discovery-service.local.pcfdev.io/
* Profile Web App:  http://profile-web.local.pcfdev.io/
* Legacy
  * Customer Service:  http://customer-service.local.pcfdev.io/v1/customers/user
