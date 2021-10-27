The buf object consists of:

## load

Loads buffer data from file asynchronous. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {objectCallback<Buffer} callback to call.

Call signature:
```ts
load: (path: string, callback?: objectCallback<Buffer> | undefined) => Promise<Buffer>;
```

## save

Saves buffer data to file asynchronous. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {Buffer} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
save: (path: string, data: Buffer, callback?: voidCallback | undefined) => Promise<void>;
```

## loadW

Loads buffer data from file multithreaded. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {objectCallback<Buffer>} callback to call.

Call signature:
```ts
loadW: (path: string, callback?: objectCallback<Buffer> | undefined) => Promise<Buffer>;
```

## saveW

Saves buffer data to file multithreaded. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {Buffer} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
saveW: (path: string, data: Buffer, callback?: voidCallback | undefined) => Promise<void>;
```