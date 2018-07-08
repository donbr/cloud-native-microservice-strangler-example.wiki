# Recompile all modules
```bash
mvn clean install -DskipDockerBuild
```

# Deploy single application
```bash
cf push -b https://github.com/cloudfoundry/java-buildpack.git
```

# Uninstall applications
```bash
cf delete -r -f discovery-service
cf delete -r -f config-service
cf delete -r -f user-service
cf delete -r -f edge-service
cf delete -r -f customer-service
cf delete -r -f legacy-edge
cf delete -r -f profile-service
cf delete -r -f profile-web
```

# Uninstall custom services
```bash
cf delete-service -f config-service
cf delete-service -f customer-service
cf delete-service -f discovery-service
cf delete-service -f edge-service
cf delete-service -f user-service
```

# Uninstall custom services
```bash
cf delete-service -f user-db
cf delete-service -f shared-db
cf delete-service -f profile-db
cf delete-service -f customer-update-mq
```