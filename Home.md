# Dependencies
* **uses a separate GitHub repository for the [Config Server](https://github.com/donbr/legacy-strangler-microservice-config)**
  * based on current behavior, I don't think it's being used for all services (it may be for some)

# Current Status
* Successfully tested [Pivotal Cloud Foundry Dev](https://pivotal.io/platform/pcf-tutorials/getting-started-with-pivotal-cloud-foundry-dev/introduction) environment
  * use **deploy.sh** after starting up PCF Dev environment
* Did not have time to debug docker issues
  * uses **run.sh** to deploy to Docker containers
* currently working on
  * legacy-edge service - need to update the service so that it doesn't register itself with Eureka
  * profile-web page - OAuth2 authentication is not working currently
    * http://user-service-brash-dingo.local.pcfdev.io/uaa/oauth/oauth/authorize
  * zipkin-tracing & hystrix-dashboard
    * if required, need to be started manually (for now)
