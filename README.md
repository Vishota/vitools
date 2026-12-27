# vitools

Small Node.js utilities, each imported by its own path:

- `vitools/EnvManager`: typed access to environment variables with defaults
- `vitools/testTime`: run a function several times and measure the time
- `vitools/asyncSafe`: a wrapper under which calls run one at a time
- `vitools/multithreadSafe`: a wrapper that lets one process at a time run the function, guarded by a file lock
- `vitools/locker`: `acquire` and `release` of a named lock (`proper-lockfile`)
- `vitools/testMultithread`: run a function in several forked processes at once

```sh
npm install vitools
```

```ts
import EnvManager from 'vitools/EnvManager'

const env = new EnvManager({ PORT: '3000' })
env.get('PORT') // the value from the environment, or '3000'
```

Known flaw: `asyncSafe` calls the wrapped function without its arguments. Written in 2023 for my own projects; published as 1.0.12, not developed since.

README written with AI assistance.
