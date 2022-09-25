# Installation
Install Mylas from NPM
```ts
npm i mylas
// Or
yarn add mylas
```

***

# Examples
Synchronous functions:
```ts
const Mylas = require("mylas");
// Or
import Mylas from "mylas";

// Save string to file
Mylas.saveS("./text.txt", "Hello world!");

// Load string from file
const loadedData = Mylas.loadS("./text.txt");

// Save JSON to file
Mylas.Json.saveS("./text.json", [{test: "Hello world"}]);

// Load JSON from file
const loadedJSON = Mylas.Json.loadS("./text.json");

/// OR
import "mylas/register";

// Save JSON to file
JSON.saveS("./text.json", [{test: "Hello world"}]);

// Load JSON from file
const loadedJSON = JSON.loadS("./text.json");
```

# Features
Explore all features in [exports](exports)