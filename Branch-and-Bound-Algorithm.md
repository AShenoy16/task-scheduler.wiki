Branch and Bound algorithm is used for solving scheduling problems in parallel computing. It explores possible task schedules, prunes the search space, and maintains information about the best-found solutions. Additionally, it supports visualization and provides a means to output the results of the algorithm.

# **Sequential**
### Initialisation
The class is initialised with information about the input Graph and the number of processors (numProcesses). It also sets up variables to keep track of the current shortest path (currentShortestPath) and the associated task (currentShortestTask). The CalculateCostFunction class is used for calculating cost functions related to the scheduling.

### DFS Branch and Bound
The dfs method, performs a depth-first search within a branch and bound framework. This method explores possible task schedules through a recursive process. It takes into account factors such as task dependencies, processor constraints, and the current best solution to prune the search space effectively.

### Partial Solutions
The algorithm maintains partial solutions, represented by the PartialSolution class, which include information about scheduled tasks, processor allocation, and other relevant data.

### Visualization and Output
The code also includes methods for displaying the current path, checking if a destination node's dependencies are fully visited, and handling visualization through the VisualisationController. It tracks the progress of the algorithm and outputs information about the best-found solutions.



# **Parallel**
The parallelised Branch and Bound algorithm is designed off the sequential branch and bound algorithm to address scheduling problems in the context of task assignment to multiple processors. It leverages the Fork-Join framework for parallel execution, processing different parts of the search space concurrently to improve performance. It maintains information about the best-found solutions and supports visualization and output of the results.


### Initialisation
Similar to the sequential version, the class is initialised with information about the input Graph, the number of processors (numProcesses), and the number of processor cores to use (numCores). It also sets up variables to keep track of the current shortest path (currentShortestPath) and the associated task (currentShortestTask). The CalculateCostFunction class is used for calculating cost functions related to the scheduling.

### Parallel Execution
This leverages Java's Fork-Join framework to parallelise the Branch and Bound algorithm. It creates a ForkJoinPool (pool) to manage parallel execution. The parallelism is achieved by processing different parts of the search space concurrently.

### DFS Branch and Bound
The parallelised algorithm dfs method, is now a subclass of RecursiveAction. Each instance of dfs represents a unit of work that can be processed in parallel. These units of work explore possible task schedules through a recursive process, considering factors such as task dependencies, processor constraints, and the current best solution to prune the search space effectively.

### Parallelism
The parallelism is achieved by forking multiple subtasks for different children nodes and processors, each potentially exploring different parts of the search space. These subtasks are then invoked in parallel by the Fork-Join pool.

### Visualisation and Output
Similar to the sequential version, the code includes methods for printing the current path, checking if a destination node's dependencies are fully visited, and handling visualisation.

