# Building Single Page applications using NodeJS

`All that you need to get started` - Just like any other application development, there is a standard way of Building, testing and deploying JavaScript UI applications.

`NodeJS`
* Its an opensource standalone javascript runtime environment (that can execute outside browser)
* Its a single threaded model, each request is handled by a single thread sequentially.

`NPM` - Node Package Manager
* manages package dependencies for NodeJs. 
* When you install Node the NPM (Node package manager for nodeJS) comes along with it.
* package contains one or more modules.
* modules are javascript libraries that you can include as dependencies.
* npm manages package dependencies by using a special file called _package.json_
*  Npm provides Dependencies and DevDependencies. dev-dependencies are modules required during development/testing, while dependencies are modules required at runtime.

`Bower` - `Deprecated - its is recommended to use npm and webpack instead`
* is another package manager but is used for managing front end dependencies like html, css, js, jquery etc
* configuration goes into bower.json

`package.json` 
* must be in the root of the project
* running 'npm install' in the project root will detect this file, install the listed dependencies and build the project
* [Package.json Intro](https://www.youtube.com/watch?v=_eRwjuIDJ2Y)

```
# save, save-dev instructs npm to store dependencies into package.json
npm install <package-name> --save
npm install <package-name> --save-dev
```
**Nodes project structure:**

[[http://www.mcs.csueastbay.edu/~grewe/CS3520/Mat/NodeJS/nodejs_express_files1.png]]

`Grunt`
* Grunt is a JavaScript task runner, a tool used to automatically perform frequent tasks such as minification, compilation, unit testing, and linting

## Minification, Transpile, Linting, ECMAScript6
How Javascript is run in browsers, 
## React JS
 * JSX

## Express JS

