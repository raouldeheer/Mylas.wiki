The dir object consists of:

# mkS

Creates directory on filesystem synchronous.
 - *path* {string} path to directory.
 
Call signature:
```ts
mkS: (path: string) => void;
```

# rmS

Removes directory on filesystem synchronous.
 - *path* {string} path to directory.

Call signature:
```ts
rmS: (path: string) => void;
```

# checkS

Checks if directory exists on filesystem synchronous.
 - *path* {string} path to directory.

Call signature:
```ts
checkS: (path: string) => boolean;
```

# mk

Creates directory on filesystem asynchronous.
 - *path* {string} path to directory.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
mk: (path: string, callback?: voidCallback | undefined) => Promise<void>;
```

# rm

Removes directory on filesystem asynchronous.
 - *path* {string} path to directory.
 - *callback* {voidCallback} callback to call.
 
Call signature:
```ts
rm: (path: string, callback?: voidCallback | undefined) => Promise<void>;
```

# check

Checks if directory exists on filesystem asynchronous.
 - *path* {string} path path to dir.
 - *callback* {booleanCallback} callback to call.

Call signature:
```ts
check: (path: string, callback?: booleanCallback | undefined) => Promise<boolean>;
```