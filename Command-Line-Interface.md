```bash
komet <alias task> [options]
```

* `-v`, `--version` – show version number
* `-a` – Execute tasks in sequence
* `--env <values>` – settings passed to task

### Examples

La opcion `--env` crea nuevos valores que están disponibles en `process.env`
```bash
komet css --env production
```

```js
console.log(process.env.production);
// production
```
