The file object consists of:

## loadS

Loads string data from file synchronous. 
Parameters:
 - *path* {string} path to load from. 

Call signature:
```ts
loadS: (path: string) => string;
```

## saveS

Saves string data to file synchronous. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {string} data to save. 

Call signature:
```ts
saveS: (path: string, data: string) => void;
```

## load

Loads string data from file asynchronous. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {stringCallback} callback to call.

Call signature:
```ts
load: (path: string, callback?: stringCallback | undefined) => Promise<string>;
```

## save

Saves string data to file asynchronous. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {string} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
save: (path: string, data: string, callback?: voidCallback | undefined) => Promise<void>;
```

## loadW

Loads string data from file multithreaded. 
Parameters:
 - *path* {string} path to load from. 
 - *callback* {stringCallback} callback to call.

Call signature:
```ts
loadW: (path: string, callback?: stringCallback | undefined) => Promise<string>;
```

## saveW

Saves string data to file multithreaded. 
Parameters:
 - *path* {string} path to save to. 
 - *data* {string} data to save.
 - *callback* {voidCallback} callback to call.

Call signature:
```ts
saveW: (path: string, data: string, callback?: voidCallback | undefined) => Promise<void>;
```