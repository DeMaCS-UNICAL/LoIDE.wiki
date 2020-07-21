These instructions will get you a copy of the project up and running on your local machine.

### Prerequisites
It requires only [Node.js&reg;](https://nodejs.org)

### Installing
Install dependencies:
 ```
 npm install
 ```

Now you can run LoIDE in development or in production mode.

### Running in production mode
In this mode, LoIDE will be optimized for production.

Start the server:
```
npm start
```

Use _LoIDE_ in a browser at:
```
http://localhost:8084
```

### Running in development mode
Run LoIDE in development mode only for development and testing purposes.

Start the server:
```
npm run start:dev
```

The browser will be opened automatically _LoIDE_ in at:
```
http://localhost:7000
```

### Note
You need an "executor" in order to run the solvers.

If you like it, you can use our [EmbASPServerExecutor](https://github.com/DeMaCS-UNICAL/EmbASPServerExecutor).
