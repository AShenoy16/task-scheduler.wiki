Welcome to the project-2-project-2-team-10 wiki!

This project revolves around the application of artificial intelligence and parallel processing to solve a challenging scheduling problem, with a strong focus on speed and performance. It is conducted in collaboration with the client, Oliver Sinnen, from the Big-As Parallel Computing Centre. The primary objective is to develop a software engineering-based solution for efficient task scheduling on parallel computer systems while ensuring rapid execution. The project involves tackling the complex scheduling problem through a branch-and-bound type algorithm, coupled with parallelisation to utilise multiple processors for enhanced solution exploration, and enabling visualisation of this algorithm.


## **Source Code**

Our source code consists of two algorithms: A-star and Branch and Bound, each located in their separate folders, with the scheduler.jar file in the root directory.

## **Folder Structure**

* algorithm/a-star/: Contains the A-star algorithm code.
* algorithm/branch-and-bound/: Contains the Branch and Bound algorithm code.
* scheduler.jar: Our executable JAR file for running the algorithms.
* controller/: Contains JavaFX files for visualisation
* io/: Contains IO reader and writer of dot file
* model/: Contains classes for graph algorithm; graph, node, edge e.g.
* visualisation/: Contains visualisation classes

## **Running The JAR file**

To execute the project, use the following command:
`java -jar scheduler.jar INPUT.dot P [OPTIONS]`

## Options

- `-o OUTPUT`: Write the algorithm's output to a custom-named output file. For example, you can use `-o custom_output` to specify a custom output filename. If not specified, the default output file will be named `INPUT-output.dot`. Feel free to customize the output filename as needed to analyze the results.
- `-p N`: Adjust 'N', uses 'N' cores for parallel execution (default is sequential)
- `-v`: Option display visualisation GUI the search algorithm 

**Note:** Ensure that the `INPUT.dot` file is in the same location as the `scheduler.jar` file for proper execution.

## Example Usage

To execute the A-star algorithm with 2 processors using the 'Nodes_7_OutTree.dot' input file and generate an output DOT file with the custom name 'customOutput.dot', run the following command:

```bash
java -jar scheduler.jar Nodes_7_OutTree.dot 2 -o customOutput
```

To execute the Branch and Bound algorithm with 2 processors using the 'Nodes_7_OutTree.dot' input file, enabling visualisation, enabling parallisation on 4 cores, and generate an output DOT file with the custom name 'customOutput.dot', run the following command:

```bash
java -jar scheduler.jar Nodes_7_OutTree.dot 2 -o customOutput -v -p 4
```
