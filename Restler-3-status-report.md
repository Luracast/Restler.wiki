> **Update:-** **Restler 3 RC** is released, [try it out](https://github.com/Luracast/Restler/tree/v3) :) Also this list is old and not updated frequently, for more up to date progress tracking we are now using **[Trello](https://trello.com/board/restler-3/507d8386884ea01d31858213)**.


(progress is updated by striking the completed task)

## Needed for Beta Release

 - <del>Custom HTTP headers for success responses</del>
 - <del>Versioning support </del>
 - <del>Support for HTTP PATCH </del>
 - Character Encoding Support (50% complete)
 - Logging support (being worked on)
 - <del>iRoute interface for creating custom Routers</del> (rejected for R3)
 - <del>iHook interface for creating custom hooks for various functionalities in Restler</del> (rejected for R3)
 - <del>Validating parameters and iValidate interface to avoid lot of boiler plate code in every method, auto document the api</del>
 - <del>Overriding options for Default*</del> (for example DefaultResponder)
 - Caching support (client side, proxy caching completed. advanced caching options planned)
 - Etag support (planned)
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