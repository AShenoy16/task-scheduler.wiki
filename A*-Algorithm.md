The A* algorithm is a search algorithm that finds the shortest path/optimal solution while considering the cost associated with each path. The A* algorithm is employed to efficiently schedule tasks in a graph while considering various factors like task dependencies and processor constraints. The algorithm is adapted to schedule tasks in a graph, where each task has a duration and dependencies on other tasks. The algorithm efficiently explores different task scheduling options to minimise the schedule's completion time.

# **Sequential**
### Initialisation
The algorithm starts by setting up an open priority queue and a closed set to keep track of visited states. It initialises a cost function that calculates the cost of a schedule based on task durations, dependencies, and other factors.

### Set Bottom-Level Values
The algorithm sets bottom-level values for every node, representing the minimum cost to complete the tasks starting from that node. Dependencies are established for entry nodes, ensuring that the algorithm considers task dependencies during scheduling.

### Initial Schedules and Main Loop
The algorithm generates initial schedules by considering valid entry nodes. Each entry node represents the starting point for a schedule. The algorithm then loops until all possible schedules are explored or a complete schedule is found. In each iteration, it selects a partial schedule with the lowest estimated cost (priority) from the open queue. If the selected schedule is complete (all tasks are scheduled), the algorithm terminates and returns the optimal schedule.

### Partial Schedules
For the selected partial schedule, the algorithm identifies free nodes (tasks that can be scheduled).It generates new partial schedules by considering valid nodes, processors, and dependencies. Each new schedule represents a potential path for scheduling tasks.

### Pruning and Validation
The algorithm performs pruning by discarding schedules that are invalid or have already been explored (closed or open set). Pruning helps reduce unnecessary exploration of states, improving the algorithm's efficiency.

# **Parallel**
The parallelised A* scheduling algorithm is an enhanced version of the A* algorithm, leveraging multiple threads to speed up exploration of the task scheduling search space concurrently. This parallelisation improves performance, making it well-suited for scheduling tasks in a graph while considering dependencies and processor constraints. 

### Initialisation
The algorithm begins by initialising a cost function and setting up the necessary data structures. Bottom-level values for each node are calculated, and dependencies are established for entry nodes.

### Parallelisation
Initial schedules are generated, typically one for each valid entry node. Each schedule represents a potential starting point for the scheduling process. To enhance performance, the algorithm utilises parallelisation. It divides the initial schedules into tasks, each of which can be processed independently. A fixed number of threads (specified as `numThreads`) are employed to process these tasks concurrently.

### Exploration
Within each thread, the algorithm explores partial schedules in parallel. It maintains a priority queue of schedules, selecting schedules with the lowest estimated cost. If the global cost (the lowest cost found among all threads) exceeds the cost of a partial schedule, that schedule is discarded to avoid exploring paths that cannot lead to an optimal solution. When a complete schedule is found, it is compared with the global cost. If it matches, the algorithm terminates all threads and returns the optimal schedule.

### Partial Schedule
Each thread generates new partial schedules by identifying free nodes, processors, and dependencies. These schedules are added to the priority queue for exploration. Parallelisation in this step accelerates the exploration process and can lead to faster convergence.

### Pruning and Validation
Similar to the non-parallelised version, the algorithm performs pruning by discarding invalid schedules or those already explored. Pruning helps to maintain the efficiency of the search.

### Result and Performance
When the optimal schedule is found, the algorithm records the global cost, terminates all threads, and returns the optimal schedule. The parallelisation strategy, when used effectively, can significantly improve performance, especially for complex scheduling problems.
