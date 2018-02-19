# NodeJS Init

___

### Run the init
What this does is create the basic `package.json`

#### package.json
```
{
  "name": "learningplayground",
  "version": "1.0.0",
  "description": "This is my playground to learn different things.",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/michaelkramer/LearningPlayground.git"
  },
  "author": "Michael Kramer",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/michaelkramer/LearningPlayground/issues"
  },
  "homepage": "https://github.com/michaelkramer/LearningPlayground#readme"
}
```

I will focus only on `main`, `scripts`, `dependencies`, `devDependencies`

##### main
The main field is a module ID that is the primary entry point to your program.

##### scripts
Here is where I will create custom `npm run ....` commands.

##### dependencies
This is all the external libraries I will use.

##### devDependencies
This is all the external libraries I will use in just development.

#### libraries

##### commander
This is a library that gives you command line elements

Package location: https://www.npmjs.com/package/commander

```
var program = require('commander');
 
program
  .version('0.1.0')
  .command('pizza')
  .option('-p, --peppers', 'Add peppers')
  .option('-P, --pineapple', 'Add pineapple')
  .option('-b, --bbq-sauce', 'Add bbq sauce')
  .option('-c, --cheese [type]', 'Add the specified type of cheese [marble]', 'marble')
  .parse(process.argv);
 
console.log('you ordered a pizza with:');
if (program.peppers) console.log('  - peppers');
if (program.pineapple) console.log('  - pineapple');
if (program.bbqSauce) console.log('  - bbq');
console.log('  - %s cheese', program.cheese);

```

* line 1: This is calling the package
* line 3-9: This sets up the program 

> `version`: which version you'd like to name it

> `command`: what you use to call the program

> `option`: This will give all the options to add to the program

* line 10: This put all the commander commands together

How to call this???? `node index.js -h`

##### foreman
This package set up the enviromental variables. `.env`

Package location: https://www.npmjs.com/package/foreman

* Create a `.env` files which will hold all your special values.

##### mariner
This package is used to create migration trail for a database

Package location: https://www.npmjs.com/package/mariner

**Steps**
* Create a file mariner.js _see file_
* run `node_modules/.bin/mariner init` this sets up mariner.
* run `node_modules/.bin/mariner create sql-action-name`