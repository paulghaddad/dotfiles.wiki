In writing software, it is an accepted idea that modularity is a great idea to for reusing code and increase the abilities and efficiencies of programmers. NPM is a node package manager that aims to solve the problem of enabling efficient collaboration and sharing of different modules.

The main problem with CDNs is maintaining updated versions of dependencies once their number starts going out of hand and sharing the same dependency files with team members working on the project.

npm init initialises a new npm project in current directory. It gives the directory a package.json file which contains information about the project’s dependencies with versions and also allows to run node scripts that perform different tasks (like testing ava, et cetera).

NPM allows us to install modules globally and locally only for the project. NPM has commands for saving individual modules globally or locally, to run tests mentioned in the scripts object and to install all dependencies mentioned in package.json.

`npm install —save` adds the module being installed to package.json as a dependency rather than a devDependency, which is what happens when we use `npm install —save-dev`.

# Common tasks

* [Creating a project](https://yarnpkg.com/en/docs/creating-a-project)
* [Managing Dependencies](https://yarnpkg.com/en/docs/managing-dependencies)
* [Global Installs](https://yarnpkg.com/en/docs/cli/global)

# Resources

* [Types of Dependencies](https://yarnpkg.com/en/docs/dependency-types)