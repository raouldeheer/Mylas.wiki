The json object consists of:

## loadS

Loads JSON from file synchronous. 
### Parameters:
 - *path* {string} path to load from. 
 - *hasComments* optional {boolean} file to load has comments in json, default false. 

### Call signature:
```ts
loadS: <T = any>(path: string, hasComments?: boolean) => T;
```

### Examples:
Using imported Json object.  
Loading file with comments.  
```ts
import { Json } from "mylas";

const loadedObject = Json.loadS("./tsconfig.json", true);

console.log(loadedObject);
```
Using imported default mylas object.  
Using type generic.  
```ts
import mylas from "mylas";

const loadedObject = mylas.json.loadS<TypeOfData>("./file.json");

console.log(loadedObject);
```
Using JSON object.  
```ts
import "mylas/register";

const loadedObject = JSON.loadS("./file.json");

console.log(loadedObject);
```

***

## saveS

Saves JSON data to file synchronous. 
### Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save. 

### Call signature:
```ts
saveS: <T = any>(path: string, data: T) => void;
```

### Examples:
Using imported Json object.  
```ts
import { Json } from "mylas";

const data = { hello: "world" };
Json.saveS("./file.json", data);
```
Using imported default mylas object.  
Using type generic.  
```ts
import mylas from "mylas";

const data: TypeOfData = { hello: "world" };
mylas.json.saveS<TypeOfData>("./file.json", data);
```
Using JSON object.  
```ts
import "mylas/register";;

const data = { hello: "world" };
JSON.saveS("./file.json", data);
```

***

## load

Loads JSON from file asynchronous. 
### Parameters:
 - *path* {string} path to load from. 
 - *callback* optional {objectCallback<T>} callback to call.
 - *hasComments* optional {boolean} file to load has comments in json. 

### Call signature:
```ts
load: <T = any>(path: string, callback?: objectCallback<T> | undefined, hasComments?: boolean) => Promise<T>;
```

### Examples:
Using imported Json object.  
Loading file with comments.  
Without callback.  
Using Await.  
```ts
import { Json } from "mylas";

const loadedObject = await Json.load("./tsconfig.json", undefined, true);

console.log(loadedObject);
```
Using imported default mylas object.  
Using type generic.  
Using callback.  
```ts
import mylas from "mylas";

mylas.json.load<TypeOfData>("./file.json", data => {
    console.log(data);
});
```
Using JSON object.  
Using Await.  
```ts
import "mylas/register";;

const loadedObject = await JSON.load("./file.json");

console.log(loadedObject);
```

***

## save

Saves JSON data to file asynchronous. 
### Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save.
 - *callback* optional {voidCallback} callback to call.

### Call signature:
```ts
save: <T = any>(path: string, data: T, callback?: voidCallback | undefined) => Promise<void>;
```

### Examples:
Using imported Json object.  
Using callback. 
```ts
import { Json } from "mylas";

const data = { hello: "world" };
Json.save("./file.json", data, () => {
    console.log("Saved!");
});
```
Using imported default mylas object.  
Using type generic.  
Using Await.  
```ts
import mylas from "mylas";

const data: TypeOfData = { hello: "world" };
await mylas.json.save<TypeOfData>("./file.json", data);
```
Using JSON object.  
```ts
import "mylas/register";;

const data = { hello: "world" };
JSON.save("./file.json", data);
```

***

## loadW

Loads JSON from file multithreaded. 
### Parameters:
 - *path* {string} path to load from. 
 - *callback* optional {objectCallback<T>} callback to call.
 - *hasComments* optional {boolean} file to load has comments in json. 

### Call signature:
```ts
loadW: <T = any>(path: string, callback?: objectCallback<T> | undefined, hasComments?: boolean) => Promise<T>;
```

### Examples:
Using imported Json object.  
Loading file with comments.  
Without callback.  
Using Await.  
```ts
import { Json } from "mylas";

const loadedObject = await Json.loadW("./tsconfig.json", undefined, true);

console.log(loadedObject);
```
Using imported default mylas object.  
Using type generic.  
Using callback.  
```ts
import mylas from "mylas";

mylas.json.loadW<TypeOfData>("./file.json", data => {
    console.log(data);
});
```
Using JSON object.  
Using Await.  
```ts
import "mylas/register";

const loadedObject = await JSON.loadW("./file.json");

console.log(loadedObject);
```

***

## saveW

Saves JSON data to file multithreaded. 
### Parameters:
 - *path* {string} path to save to. 
 - *data* {T} data to save.
 - *callback* optional {voidCallback} callback to call.

### Call signature:
```ts
saveW: <T = any>(path: string, data: T, callback?: voidCallback | undefined) => Promise<void>;
```

### Examples:
Using imported Json object.  
Using callback. 
```ts
import { Json } from "mylas";

const data = { hello: "world" };
Json.saveW("./file.json", data, () => {
    console.log("Saved!");
});
```
Using imported default mylas object.  
Using type generic.  
Using Await.  
```ts
import mylas from "mylas";

const data: TypeOfData = { hello: "world" };
await mylas.json.saveW<TypeOfData>("./file.json", data);
```
Using JSON object.  
```ts
import "mylas/register";;

const data = { hello: "world" };
JSON.saveW("./file.json", data);
```
