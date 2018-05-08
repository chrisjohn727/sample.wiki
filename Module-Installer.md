The Module Installer is a command line tool that provides management capabilities for the kognifai module catalog. It can be used during development, as part of a build process or as part of the installation process for an application. Internally Module Installer uses the existing Module endpoint on kognifai server to perform the supported operations.

![](https://github.com/chrisjohn727/sample/blob/master/images/Module%20Installer.png)

### Supported operations
##### Install
Installs a module using the specified definition in JSON format.
```
Poseidon.Module.Installer install <module definition file path> 
```
Sample usage
```
Poseidon.Module.Installer install ../../Test/TestModule.manifest.json  
```
Uninstall
Uninstalls the module with specified id
```
Poseidon.Module.Installer uninstall <moduleId> 
```
Sample usage
```
Poseidon.Module.Installer uninstall b27d83b7-f5c8-4984-b38b-e470afd7168d 
```
Query

Returns a list of installed modules
Sample usage
```
Poseidon.Module.Installer query 
```
Options

The following options are available for all operations
```
-u
```
```
-a	Poseidon Server base address. Optional. Defaults to http://localhost/Poseidon
```
