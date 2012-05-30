(will be updated on progress, by striking the completed task)

## Needed for Beta Release

 - <del>Custom HTTP headers for success responses</del>
 - <del>Versioning support </del>
 - <del>Support for HTTP PATCH </del>
 - Character Encoding Support (50% complete)
 - Logging support (being worked on)
 - iRoute interface for creating custom Routers (being considered)
 - iHook interface for creating custom hooks for various functionalities in Restler (being considered)
 - Validating parameters and iValidate interface (most likely in, this will avoid lot of boiler plate code in every method)
 - Overriding options for Default* (for example DefaultResponder)
 - Caching support (basic support completed. advanced options being considered)
 - Etag support (requires planning)
 - Universal Routes/unlimited params  using * (example:- `GET target/*` to match any route that begins with `target` like `target\one\` `target\one\two\three` will call the respective function and pass all else as params)
 -  <del>Testing new routing syntax which allows more verbose urls (example:- `GET target/page{pageNumber}`)</del>

## Needed for Release

 - Coming up with a list of reserved names
 - Code cleanup and adhere strict PHP coding standards
 - Examples for 
- the new features 
- features that do not have examples in Restler 2
- features that have changed in Restler 3
- db integration examples using different ORMs / ActiveRecord etc
- NOSQL examples using modern databases
- Installation instructions and configurations for IIS
- Cloud hosting

## Just after Release

 - Videos
- Introduction to Restler
- Why Restler?
- Installing Restler
- Restler Advantages
- Pragmatic REST with Restler
- ...

 - Info-graphic to compare and highlight Restler features with other popular solutions