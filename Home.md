## Introduction
Service Oriented Architecture (SOA) supposes one big application is split to multiple independent web services – WS1, WS2, WS3 … WSN. The web services could be hosted on multiple servers. Some of the web services could be hosted together, another could be single on their host.

**SOA based application:**

![SOA app](https://2.bp.blogspot.com/-MGMTY-xrzEA/WPicJkNxQLI/AAAAAAAAAeI/BxNPNcWZTe8_RzidKqhllK3wcgSP_WCngCLcB/s640/SOA%2Bbased%2Bapplication.png)

The services needs to call to each other. E.g. WS1 need to call WS2. First we need to check whether the WS2 is available under the same JVM where WS1 exists. If not we need to do something like this.

**Remote call chain:**

![chain](https://1.bp.blogspot.com/-TM78fr0hFXs/WPicJo6m86I/AAAAAAAAAeE/fA2NIV-n1PEIAWHEd0-3o7PeuegFQn9KgCLcB/s640/Remote%2Bcall%2Bchain.png)

Then continue with the obtained results.
To make it easier and simplify the calls for developers the library adds a way to wrap such calls in a proxy (where remote calls are necessary) or call web service directly if implementation is available locally.

The solution is based on Controller interfaces marked with swagger2 annotations. The ControllerFactory is used when we need to call a Controller. On request the ControllerFactory checks Spring’s application context whether there is a bean implementing the requested Controller interface. If there is such a local bean it is returned to be called locally. If there is no bean implementing the interface a Proxy is created. The proxy wraps each method to remote call. On method call it executes Remote call chain internally and return the call results.

To execute the remote calls we need to resolve URLs where the remote service is hosted. It is ControllerURLResolver responsibility. 

## How to use
1. Define contract.
Here all required Controllers interfaces must be declared. Also we may need to add here POJO classes for all necessary Data Transfer Objects (DTO). The controller interfaces must be annotated with @RequestMapping (to resolve REST API for the calls). Also method parameters primitives must be marked @RequestParam (to let Proxy invoker serialize arguments) to be sent to remote REST API. If parameter is a DTO – POJO class it’s serialized in a JSON using fields names.
[CODE]

2. Define one or more application modules which implement the defined contract.
The module must implement declared controllers providing all necessary business logic. If a module needs a controller implemented in another module add the core library, and specify how to resolve remote URL for the external module calls.
[CODE]

3. Get the controller interface for the externally implemented module via ControllerFactory.
[CODE]

Or just @Autowire the externally implemented controller (support must be added in the future release)
[CODE]

4. Call the remote controller to get results.
[CODE]
