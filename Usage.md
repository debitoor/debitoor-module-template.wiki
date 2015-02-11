Debitoor project template for modules. Use it to setup the usual testing tools we use (mocha, jshint and chai) with the preferred options. Used with the [create-project](https://github.com/mafintosh/create-project) command-line tool.

# Usage

Install the `create-project` tool if necessary.

    npm install -g create-project

Then create a new module with an optional description.

    create-project my-debitoor-module e-conomic/debitoor-module-template --description "My module"
    cd my-debitoor-module
    npm install
    npm test