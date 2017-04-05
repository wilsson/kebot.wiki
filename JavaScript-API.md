komet API

### komet.task([,options])

#### options
Type: `Object`

##### options.alias
Type: `String`

`alias` Name of the task to use by the CLI.
```bash
komet my-task
```
##### options.entry
Type: `String`

`alias` The path of your node script.

##### options.command
Type: `String`

##### options.dedepndsof
Type: `Array`

`dedepndsof` Task dependencies, are executed sequentially and at the end the main task is executed