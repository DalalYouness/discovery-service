# Eureka Registry Service

The Service Discovery server powered by **Netflix Eureka**. It allows microservices to find and communicate with each other without hardcoding IP addresses.

## 📊 Monitoring
Access the Eureka dashboard to see registered instances:
- **URL**: `http://localhost:8761`

## 🔧 Setup
- Annotate the main class with `@EnableEurekaServer`.
- Ensure other services have the `eureka-client` dependency.
