# Using hebel

This usage guide shows how to run hebel on UUIDs and IDs, from a one-off text check check to a step in a CI job.

```sh
npx hebel sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N identifiers |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
