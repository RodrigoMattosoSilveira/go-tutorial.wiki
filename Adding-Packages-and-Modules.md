# Application
* Create an application folder:
  * $ `mkdir hello`
* Navigate to it
  * $ `cd hello`
* Write the application
  * Use your favorite development editor to write the application
* Initialize the application's go.mod:
  * $ `go mod init example.com/hello`

# Packages
* Import the package in the application
  * Use your favorite development editor to edit the application
* Update the application's go.mod
  * $ `go mod tidy`

# Modules
## Write the Module
* Create a module folder
  * $ `mkdir greetings`
* Navigate to it
  * $ `cd greetings
* Write the module
  * Use your favorite development editor to write the module
* Initialize the module's go.mod:
  * $ `go mod init example.com/greetings`
## Use the Module in the Application
* Import the module into the application
  * Use your favorite development editor to write the module
* Update the application's go.mod to redirect the module to its local version
  * $ `go mod edit -replace example.com/greetings=../greetings`
* Update the application go.mod to use the module
  * $ `go mod tidy`