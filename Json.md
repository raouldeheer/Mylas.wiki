The json object consists of:

## loadS

Loads JSON from file synchronous. 
Parameters:
 - *path* {string} path to load from. 
 - *hasComments* {boolean} file to load has comments in json. 

Call signature:
```ts
loadS: <T = any>(path: string, hasComments?: boolean) => T;
```

## saveS

Saves JSON data to file synchronous. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save. 

Call signature:
```ts
saveS: <T = any>(path: string, data: T) => void;
```

## load

Loads JSON from file asynchronous. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {objectCallback<T>} callback to call.
 - *hasComments* {boolean} file to load has comments in json. 

Call signature:
```ts
load: <T = any>(path: string, callback?: objectCallback<T> | undefined, hasComments?: boolean) => Promise<T>;
```

## save

Saves JSON data to file asynchronous. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
save: <T = any>(path: string, data: T, callback?: voidCallback | undefined) => Promise<void>;
```

## loadW

Loads JSON from file multithreaded. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {objectCallback<T>} callback to call.
 - *hasComments* {boolean} file to load has comments in json. 

Call signature:
```ts
loadW: <T = any>(path: string, callback?: objectCallback<T> | undefined, hasComments?: boolean) => Promise<T>;
```

## saveW

Saves JSON data to file multithreaded. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
saveW: <T = any>(path: string, data: T, callback?: voidCallback | undefined) => Promise<void>;
```
