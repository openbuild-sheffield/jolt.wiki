The framework includes various response entities, in Sources/OpenbuildExtensionPerfect, that can either be used directly or extended in your modules, these ensure your application returns responses in a standardised format.  Each entity implements PerfectLibs JSONConvertibleObject

# Documentation 

Your response entities should include an extension implementing CustomReflectable stating what properties should be defined for documentation, they should also implement OpenbuildExtensionPerfect/DocumentationProtocol that currently defines static func describeRAML()

# Provided Entities

## ResponseModel200Entities

File: model.ResponseModel200Entities.swift

Should be extended: Yes

Use case: Successful response for a list of entities

Example code:

```
import OpenbuildExtensionPerfect

public class ModelRole200Entities: ResponseModel200Entities, DocumentationProtocol {
    
    //Used for documentation 
    public var descriptions = [
        "error": "An error has occurred, will always be false",
        "message": "Will always be 'Successfully fetched the entities.'",
        "entities": "Object describing the roles."
    ]

    public init(entities: ModelRoles) {
        super.init(entities: entities)
    }

    public static func describeRAML() -> [String] {
        
        //Get docs from cache or generate cache and return
        if let docs = ResponseDocumentation.getRAML(key: "RouteAuth.ModelRole200Entities") {

            return docs

        } else {

            let entities = ModelRoles()
            entities.addRole(ModelRole(role_id: 1, role: "RoleExample"))
            entities.addRole(ModelRole(role_id: 2, role: "RoleAnotherExample"))

            let model = ModelRole200Entities(entities: entities)
            let aMirror = Mirror(reflecting: model)
            let docs = ResponseDocumentation.genRAML(mirror: aMirror, descriptions: model.descriptions)

            ResponseDocumentation.setRAML(key: "RouteAuth.ModelRole200Entities", lines: docs)

            return docs

        }

    }

}

extension ModelRole200Entities: CustomReflectable {

    open var customMirror: Mirror {
        return Mirror(
            self,
            children: [
                "error": self.error,
                "message": self.message,
                "entities": self.entities
            ],
            displayStyle: Mirror.DisplayStyle.class
        )
    }

}
```

Example json response:

```
{
  "entities": {
    "roles": [
      {
        "role": "Admin",
        "_jsonobjid": "Auth.Role",
        "role_id": 1
      },
      {
        "role": "Editor",
        "_jsonobjid": "Auth.Role",
        "role_id": 2
      }
    ],
    "_jsonobjid": "Auth.Roles"
  },
  "_jsonobjid": "responseModel200Entities",
  "message": "Successfully fetched the entities.",
  "error": false
}
```

## ResponseModel200Entity

File: model.ResponseModel200Entity.swift

Should be extended: Yes

Use case: Successful response for an entity

Example code:

```
import OpenbuildExtensionPerfect

public class ModelRole200Entity: ResponseModel200Entity, DocumentationProtocol {
    
    //Used for documentation 
    public var descriptions = [
        "error": "An error has occurred, will always be false",
        "message": "Will always be 'Successfully created/fetched the entity.'",
        "entity": "Object describing the role."
    ]

    public init(entity: ModelRole) {
        super.init(entity: entity)
    }

    public static func describeRAML() -> [String] {
        
        //Get docs from cache or generate cache and return
        if let docs = ResponseDocumentation.getRAML(key: "RouteAuth.ModelRole200Entity") {

            return docs

        } else {

            let entity = ModelRole(role_id: 1, role: "RoleExample")
            let model = ModelRole200Entity(entity: entity)
            let aMirror = Mirror(reflecting: model)
            let docs = ResponseDocumentation.genRAML(mirror: aMirror, descriptions: model.descriptions)

            ResponseDocumentation.setRAML(key: "RouteAuth.ModelRole200Entity", lines: docs)

            return docs

        }

    }

}

extension ModelRole200Entity: CustomReflectable {

    open var customMirror: Mirror {
        return Mirror(
            self,
            children: [
                "error": self.error,
                "message": self.message,
                "entity": self.entity
            ],
            displayStyle: Mirror.DisplayStyle.class
        )
    }

}
```

Example json response:

```
{
  "_jsonobjid": "responseModel200Entity",
  "message": "Successfully created/fetched the entity.",
  "entity": {
    "role": "Admin",
    "_jsonobjid": "Auth.Role",
    "role_id": 1
  },
  "error": false
}
```

## ResponseModel200EntityDeleted
File: model.ResponseModel200EntityDeleted.swift

## ResponseModel200EntityUpdated
File: model.ResponseModel200EntityUpdated.swift

## ResponseModel200Messages
File: model.ResponseModel200Messages.swift

## ResponseModel400
File: model.ResponseModel400.swift

## ResponseModel400Messages
File: model.ResponseModel400Messages.swift

## ResponseModel403
File: model.ResponseModel403.swift

## ResponseModel404
File: model.ResponseModel404.swift

## ResponseModel422
File: model.ResponseModel422.swift

## ResponseModel500
File: model.ResponseModel500.swift

## ResponseModel500Messages
File: model.ResponseModel500Messages.swift

## ResponseModel500NoResponseHandler
File: model.ResponseModel500NoResponseHandler.swift