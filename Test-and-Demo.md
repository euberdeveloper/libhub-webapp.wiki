# Testing and setting up a Demo of the project

## Testing the project

### Test Cases
[Excel with test cases](https://docs.google.com/spreadsheets/d/1JMguSt0gJq4Fxzq-TtnCcja0np2fkF2zLEZArML1SVQ/edit#gid=1999118864)

### Postman tests
The postman tests use Newman and a file called postman_environment to supply the test data.<br>
To run tests with postman execute
```bash
npm run test:postman
```
### Mocha tests
To run tests with mocha execute
```bash
npm run test:mocha
```

## Demoing the project

### Live Demo
A live demo is available [here](link_to_heroku)

### Demoing the webapp
Make sure you
* have cloned the repository on your machine
* have installed Node.js and Node Package Manager
* are in the project repository

#### Project setup
```
npm install
```

##### Compiles and hot-reloads for development
```
npm run serve
```

##### Compiles and minifies for production
```
npm run build
```

##### Lints and fixes files
```
npm run lint
```

##### Accessing the Demo
The webapp Demo will be available on the local network at port 8080

##### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).