Visualisation of the search algorithm was implemented using the Branch and Bound Algorithm rather than A*. This was because Branch and Bound is often considered better for visualization than A* due to its naturally forming tree structure, sequential progression, and explicit focus on finding optimal solutions. The tree-like structure in B&B simplifies visualisation, as each node in the tree represents a partial solution and allows users to follow the step-by-step progression as it systematically refines its solution. This sequential exploration provides a clear and intuitive way to visualise the algorithm's search process. Visualising the Branch and Bound algorithm for task scheduling can provide insights into how the algorithm optimally assigns tasks to processors while considering dependencies and constraints. The visualisation was done using JavaFX for both the sequential and parallel to dynamically update the UI to visualise the implementations of the Branch and Bound algorithm.

### Overview
The Branch and Bound algorithm divides the scheduling problem into subproblems, exploring them systematically to find the optimal solution. Visualising the algorithm can help in understanding how tasks are assigned to processors and how the algorithm iteratively improves its solutions.

### Sequential Visualisation
The sequential visualisation of the Branch and Bound algorithm is executed within a JavaFX-based user interface. Here are the key components and features:

### Graph Visualisation
The task graph is visualised using the GraphStream library. Each node in the graph represents a task, and edges represent dependencies between tasks.

### Schedule Visualisation
A stacked bar chart is used to visualise the assignment of tasks to processors over time. Each bar represents a task, and its color corresponds to the processor it is assigned to. The timeline on the X-axis shows the order of task execution.

### Performance Monitoring
The user interface displays the CPU and memory usage using percentage circle chart widgets. These widgets provide real-time feedback on resource consumption. A timer also shows the elapsed time as the algorithm progresses. It allows users to track the algorithm's efficiency.

### Parallel Visualisation
The parallel version of the Branch and Bound algorithm has a similar visualisation interface. It includes the same components for graph, schedule, and performance monitoring. Here are the additional features specific to the parallel implementation:

### Queue Visualisation
Partial solutions found by different threads are added to a queue. The interface periodically visualises these partial solutions, providing insight into the parallel exploration of the solution space.

### Multi-threaded Scheduling
The parallel algorithm splits the task into multiple threads for concurrent exploration. The interface can depict this parallel execution, showing how each thread contributes to finding the optimal solution.
