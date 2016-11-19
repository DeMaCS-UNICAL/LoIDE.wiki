## Detailed description of main features (functional requirements)

- **Function**: Download file
  - **Description**: User selects the proper button to download input program (text)
  - **Inputs**: Input program (text)
  - **Source**: Text is submitted as input by the user 
  - **Outputs**: File .txt (or possible other formats)
  - **Destination**: Download and save on local computer or other devices

- **Function**: Insert examples to test
  - **Description**: User can click on many typical problems, ready to be solved
  - **Inputs**: Input problem (text)
  - **Source**: Insertion of the problem in editor is automatically performed by the app
  - **Outputs**: Solution of the problem 
  - **Destination**: App returns output as the problem is solved by the selected ASP Solver 

- **Function**: Syntax highlighting
  - **Description**: Text is highlighted with different colors according to part of the ASP syntax, such as comments, terms, aggregate literals
  - **Inputs**: Input program (text) 
  - **Source**: Text will be provided in input by the user in the text editor 
  - **Outputs**: Syntax highlights
  - **Destination**: Syntax will be managed by the text editor _Ace_, integrated in the app according to ASP language

- **Function**: Interactive report of syntax errors
  - **Description**: User clicks the error icon in the proper line, a report of possible syntactic errors will be displayed
  - **Inputs**: Input program (text)
  - **Source**: Text will be submitted as input by the user 
  - **Outputs**: Syntactic errors will be displayed
  - **Destination**: Syntactic errors will be detected by the text editor _Ace_

- **Function**: Choose Solver
  - **Description**: Program can be evaluated by a number of listed solvers 
  - **Inputs**: Input program (text)
  - **Source**: Text will be submitted as input by the user or selected from several examples 
  - **Outputs**: Output from the selected solver 
  - **Destination**: ASP solver chosen

- **Function**: Customize solver options  
  - **Description**: User can choose an option that filtering or enriching output from the chosen solver 
  - **Inputs**: Solver option
  - **Source**: Selected by the user 
  - **Outputs**: Solver output according to selected solver option
  - **Destination**: ASP solver chosen 
  - **Pre-condition**: Solver must be selected  

- **Function**: Display results from the solver 
  - **Description**: Results appear in the right container. They consist of the answer sets and possibly some debugging information
  - **Outputs**: Visualization of execution results 
  - **Destination**: Gui