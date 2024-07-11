
The Data-Cockpit is a set of multiple components held by maven multi-modules project structure. 

The different modules of the project are meant to be used by using their personal jar library available on Maven Central Repository. 

## Components introduction

Each Data-Cockpit component is responsible for particular features and once put all together will form the Data-Cockpit program. 
Anyone is free to use or not use one or multiple components of the Data-Cockpit in its project. Here stand information about the components : 


### Tree Component : 

The Tree component is responsible for the enumeration of all the availible Experiment configuration within the program and will display them by using its own GUI. 
The ExperimentExecutionManager class is used to start the enumeration of all available Experiment's implementations and should recieve as contructor parameters a Database implementation and a Visualizer implementation in order to make the entire Data-Cockpit works. 
It's importante to note that the Tree could be used by it's own without any direct dependencies to other components. In such case, the Tree component would only process through the object iteration without any form of data visualization. 


### Database Component : 

The Database component registers all the Datapoint object created by the Tree and will manage them in order to redistribute them to the visualizer component or any other visualizer tools a user may have produced. In a standard use of the Data-Cockpit program (when all components are put together), the AbstractResultManager is used with the addDataPoint method API to insert new Datapoints to the Database. If the Database component is used alone, the user is responsible for this implementation. 


### Visualizer Component : 

The Visualizer component is responsible for Data rendering by using various available graphs. It fetch the content of the Database component and compute the recieved information.
In order to make it work, the AdvancedDataRetriever should be able to recieve data from a Database component or any other implementation a user could provide. 


### General_libraries Component: 

The General Libraries component is a dedicated module that offers various interfaces used by the three previous Data-Cockpit component. Its main role is to distribute resources to other components and it is holding different utility classes the Data-Cockpit modules rely on. 
This component allow other component to be free of internal dependencies to the other Data-Cockpit components. When using one of the Data-Cockpit module, the General_libraries ressources will be available through transitive dependency. 


### Experiments : 

This package is not following the same definition as the other components as it is not a module designed for release. The Experiment module is offered with this project in order to demonstrate a full use of the Data-Cockpit with a first Experiment implementation. It serves as an entryoint for the overall program. 

In order to take a good start with the Data-Cockpit program, checking out the Experiments module content is a good first approach. The idea is to let the users create there own Experiment implementations in there. 


- A component diagram of the program is available [HERE](https://github.com/heiafr-isc/Data-Cockpit/blob/main/doc/cockpit%20diagramme%20de%20composant%20v1.png)