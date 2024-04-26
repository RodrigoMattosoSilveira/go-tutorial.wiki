# Key Things to Know
* [Go by Example](https://gobyexample.com/)
* [Environment Variables](https://pkg.go.dev/cmd/go#hdr-Environment_variables)
  * [Setting GOPATH](https://go.dev/wiki/SettingGOPATH)
  * [GOPATH, GOROOT, GOBIN](https://www.programming-books.io/essential/go/gopath-goroot-gobin-d6da4b8481f94757bae43be1fdfa9e73). 
  * [A clean way to pass configs in a Go application](https://dev.to/ilyakaznacheev/a-clean-way-to-pass-configs-in-a-go-application-1g64)
* [GO Modules](https://go.dev/wiki/Modules#quick-start)
  * [An introduction to Packages, Imports and Modules in Go - Easy Read](https://www.alexedwards.net/blog/an-introduction-to-packages-imports-and-modules#Modules)
  * [Adding Packages and Modules - Practical](https://github.com/RodrigoMattosoSilveira/go-tutorial/wiki/Adding-Packages-and-Modules)
* Use Cases
  * [Navigating to new workspace](https://github.com/RodrigoMattosoSilveira/go-tutorial/wiki/Development-Use-Cases)
  * [GO.WORK best practices](https://github.com/RodrigoMattosoSilveira/go-tutorial/wiki/GO.WORK-best-practices)
* Databases
  * [Assessing databases](https://go.dev/doc/database/)
    * mysql 
      * installed MySQL database without a root password. To secure it run: `mysql_secure_installation` 
      * MySQL is configured to only allow connections from localhost by default. To connect run: `mysql -u root`
      * To start mysql now and restart at login: `brew services start mysql`
      * Or, if you don't want/need a background service you can just run: `/usr/local/opt/mysql/bin/mysqld_safe --datadir\=/usr/local/var/mysql`
# Links and References
* [GO Documentation](https://go.dev/doc/)
* [Practical GO Lessons](https://www.practical-go-lessons.com/)
* [The twelve factor app](https://12factor.net/)