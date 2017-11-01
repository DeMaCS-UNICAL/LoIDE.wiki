![Sequence Diagram](https://github.com/DeMaCS-UNICAL/LoIDE/blob/1b0e765384985bcea78ae9e90a1257d5a5b9d0e5/docs/documentation/sq.png?raw=true)
The Gui opens a communication canal with the web server Node with the setted configurations (solver options, program).

Meanwhile, the Gui, listens to receive the data or eventual errors from the web server.

The web server, just received the data, opens a communication canal with the web socket EmbASPServerExecutor.

EmbASPServerExecutor receives the data, checks before processing them, and if they are invalid, sends an error message, otherwise, processes them with DLV or CLingo solver, based on the request, and sends them to the web server who is waiting for a response.     

The data, goes up again until the Gui that will show them on the right container.