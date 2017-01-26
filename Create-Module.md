#Create Module

To create a module add a directory in the 'Sources' directory with the prefix 'Route'

##Info.plist

Each module requires an Info.plist file with the following as a minimum:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Name</key>
    <string>yourmodule</string>
    <key>Routes</key>
    <array>
        <string>RouteYourModule.RouteSample</string>
    </array>
</dict>
</plist>
```

### Optional - Installer

Optional installer class is run when the application is started, can handle installing upgrading tables and other tasks.

```
    <key>Install</key>
    <string>RouteAuth.Installer</string>
```

Docs to follow...

### Optional - Data Connection

Data connection for the module to use...

```
    <key>DataConnection</key>
    <dict>
        <key>Type</key>
        <string>mysql</string>
        <key>Connection</key>
        <string>local</string>
    </dict>
```

Docs to follow...

## Create a route file

By convention route files are prefixed with "route."  e.g. route.Test.swift

Each file should contain the following:
* a class that extends OpenbuildExtensionPerfect.RequestProtocol, this validates the request and handles documentation
* a closure that handles a validated request and sets a response
* a class that extends OpenbuildRouteRegistry.FactoryRoute, this defines the responses that are allowed, sets the method and URI and handlers

Simple example:

```
//File: Sources/RouteDemo/route.DemoTest.swift

import Foundation
import PerfectLib
import PerfectHTTP
import OpenbuildExtensionCore
import OpenbuildExtensionPerfect
import OpenbuildRouteRegistry
import OpenbuildSingleton

//Class to document and validate the request 
//By convention is named Request + ModuleName + RouteDescription
public class RequestDemoTest: OpenbuildExtensionPerfect.RequestProtocol {

    //Boiler plate
    public var method: String
    
    //Boiler plate
    public var uri: String
    
    //The description used this the documentation
    public var description: String = "Test developer module"
    
    //Bolier plate
    public var validation: OpenbuildExtensionPerfect.RequestValidation

    //Need to be defined
    public init(method: String, uri: String){

        //Set the method
        self.method = method
        
        //Set the uri
        self.uri = uri
        
        //Set the request validator
        self.validation = OpenbuildExtensionPerfect.RequestValidation()

        //Validators are optional, but you should write / use them!
        //See documentation on validators
        self.validation.addValidators(validators: [
            ValidateUriAnimal,
            ValidateBodyName
        ])

    }

}

//Closure for handling a valid request
//By convention is named handlerRoute + ModuleName + RouteDescription
public let handlerRouteDemoTest = { (request: HTTPRequest, response: HTTPResponse) in
    
    //Get the response handler or return
    guard let handlerResponse = RouteRegistry.getHandlerResponse(
        uri: request.path.lowercased(),
        method: request.method,
        response: response
    ) else {
        return
    }

    do {
        
        //Set vars based on validated user input
        let animal = request.validatedRequestData?.validated["animal"] as! String
        let name = request.validatedRequestData?.validated["name"] as! String
        
        //We only know about cats...
        if animal != "cat" {

            handlerResponse.complete(
                status: 404,
                model: ResponseModel404(uri: request.uri, method: request.method.description)
            )

            return

        }
        
        handlerResponse.complete(
            status: 200,
            model: ModelAnimal200Entity(animal: animal, name: name)
        )

    } catch {

        handlerResponse.complete(
            status: 500,
            model: ResponseModel500Messages(messages: [
                "message": "Failed to generate a successful response."
            ])
        )

    }

}

//Class to register the request and define allowed responses
public class RouteDemoTest: OpenbuildRouteRegistry.FactoryRoute {

    override public func route() -> NamedRoute? {

        let handlerResponse = ResponseDefined()
        
        // See documentation on response entities for details
        handlerResponse.register(status: 200, model: "RouteDemo.ModelAnimal200Entity")
        
        // Register not found and server error responses
        handlerResponse.register(status: 404)
        handlerResponse.register(status: 500)

        // Set the method, uri (this on includes variable animal) and handlers
        return NamedRoute(
            handlerRequest: RequestDemoTest(
                method: "post",
                uri: "/api/demo/{animal}"
            ),
            handlerResponse: handlerResponse,
            handlerRoute: handlerRouteDemoTest
        )

    }

}

```

## Load the module in the application

In the main config file (config.plist) add the module to the routeModules section:

```
    <key>routeModules</key>
    <array>
        ...
        <string>./Sources/RouteDemo/Info.plist</string>
    </array>
```