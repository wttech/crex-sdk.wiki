SDK documentation can be found under [https://mateuszluczak.github.io/crex-sdk](JSDoc)

This Wiki is an in-depth guide for using command line tool called `ce` which is available when sdk is installed globally

## Installation
```
npm install crex -g
```

## General
### Default environment
When no additional configuration provided/any paramters passed CLI will use `localhost:4502` with credentials `admin`/`admin` as default environment.
### Import/Export from target environment
Parameter `-t` can be used to pass environment string
```
$ ce export content/default/en-gb/brand -t admin:admin@localhost:4502
```
### AuthFile
When file named `auth.json` is created in the working directory of the CLI it will be used for the environment configuration
`auth.json`
```
{
  "user": "admin",
  "password": "admin",
  "url": "localhost",
  "port": 4502
}
```
When CLI finds `auth.json` all commands will be using the cocnfiguration
```
$ ce export content/default/en-gb/brand
```
### AuthFile with multiple environments
`auth.json`
```
{
  "int": {
    "user": "admin",
    "password": "admin",
    "url": "localhost",
    "port": 4502
  },
  "prod": {
    "user": "admin",
    "password": "admin",
    "url": "localhost",
    "port": 6502
  }
}
```
With `auth.json` containg more configurations `-e` parameter **must** be provided to specify which configuration should be used
```
$ ce export content/default/en-gb/brand -e prod
```
## Import
### Basic usage
### Import from specific


## Export
### Basic usage