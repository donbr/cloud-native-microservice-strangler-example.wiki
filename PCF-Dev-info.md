# Starting up the environment
* initial set up of the PCF Dev environment with 10 GB of memory
```bash
cf dev start -m 10000
```
* subsequent starts
```bash
cf dev start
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

# backing services
## PCF Dev
```bash
cf create-service p-mysql 1gb user-db
cf create-service p-mysql 1gb shared-db
cf create-service p-mysql 1gb profile-db
cf create-service p-rabbitmq standard customer-update-mq
```
## IBM Cloud
* there will be a charge for these services
```bash
cf create-service compose-for-mysql standard 1gb user-db
cf create-service compose-for-mysql standard 1gb shared-db
cf create-service compose-for-mysql standard 1gb profile-db
cf create-service compose-for-rabbitmq standard customer-update-mq
```
