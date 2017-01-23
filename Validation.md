Body, uri and auth token elements can be validated by setting vars with OpenbuildExtensionPerfect.RequestValidationBody and OpenbuildExtensionPerfect.RequestValidationUri and OpenbuildExtensionPerfect.RequestValidationToken respectively

By convention they are named validate. + ValidationLocation + VariableName

The following types are supported at present:

String:
* min - minimum length 
* max - maximum length
* regex - patten match
* email - is an email address

Integer:
* min - minimum number 
* max - maximum number

Examples:

##Validate an email address in body
```
import OpenbuildExtensionPerfect

let ValidateBodyEmail = RequestValidationBody(
    name: "email",
    required: true,
    type: RequestValidationTypeString(
        email: true
    )
)
```

##Validate a number - role_id - in uri
```
import OpenbuildExtensionPerfect

let ValidateUriRoleId = RequestValidationUri(
    name: "role_id",
    required: true,
    type: RequestValidationTypeInt(
        min: 1,
        max: 4294967295
    )
)
```

###Validate with regex - username - in body

Belt and braces example, min and max are not needed as they are handled by the regex

```
import OpenbuildExtensionPerfect

let ValidateBodyUsername = RequestValidationBody(
    name: username,
    required: true,
    type: RequestValidationTypeString(
        min: 3,
        max: 255,
        regex: "^[A-Za-z0-9]{3,255}$"
    )
)
```