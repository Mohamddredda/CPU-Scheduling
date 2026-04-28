# CPU Scheduling Algorithms Simulator 🖥️

This repository contains implementations of various **CPU Scheduling Algorithms** typically used in Operating Systems. The project is designed to demonstrate how different scheduling techniques affect process execution, waiting time, and turnaround time.

## 🚀 Features
The project includes the following scheduling algorithms:
* **First-Come, First-Served (FCFS):** Processes are attended to in the order they arrive in the ready queue.
* **Shortest Job First (SJF):** Non-preemptive and preemptive versions that prioritize processes with the smallest execution time.
* **Round Robin (RR):** Each process is assigned a fixed time slot (quantum) in a cyclic manner.
* **Priority Scheduling:** Processes are scheduled based on priority level.

## 📊 Performance Metrics
For every algorithm implemented, the simulator calculates:
1.  **Waiting Time:** The total time a process spends waiting in the ready queue.
2.  **Turnaround Time:** The total time from the submission of a process to its completion.
3.  **Average Waiting & Turnaround Times:** To compare the efficiency of different algorithms.

## 🛠️ Built With
* **C / C++** (or your specific language) - Core logic and algorithm implementation.

## 📖 How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Mohamddredda/CPU-Scheduling.git](https://github.com/Mohamddredda/CPU-Scheduling.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd CPU-Scheduling
    ```
3.  **Compile the source code:**
    *(Example using GCC)*
    ```bash
    gcc main.c -o scheduler
    ```
4.  **Run the executable:**
    ```bash
    ./scheduler
    ```

## 📂 Project Structure
* `FCFS.c` - Implementation of First-Come, First-Served logic.
* `SJF.c` - Implementation of Shortest Job First logic.
* `Round_Robin.c` - Implementation of Round Robin logic.
* `Priority.c` - Implementation of Priority-based logic.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
