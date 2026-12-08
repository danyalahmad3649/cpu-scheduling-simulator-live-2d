# CPU Scheduling Simulator

**Operating Systems Lab Design Project**  
Department of Computer Software Engineering, University of Engineering and Technology (UET), Mardan

> **Documentation status:** This documentation describes the agreed project scope and intended implementation. The actual source code was not provided in this chat, so implementation-specific commands, screenshots, and test outcomes must be checked against the finished application before submission.

## 1. Project overview

The CPU Scheduling Simulator is a Windows desktop educational application intended to demonstrate how an operating system selects processes for CPU execution. It provides process input, scheduling algorithm selection, Gantt-chart visualization, performance calculations, and algorithm comparison.

The planned desktop stack is **React + Vite + Electron**, with JavaScript scheduling logic. The initial application does not require PostgreSQL or MySQL because scheduling calculations can be performed locally.

## 2. Problem statement

CPU scheduling is an important operating-system responsibility, but students can find it difficult to understand process order, preemption, CPU idle periods, and the effect of different scheduling policies from textbook examples alone. Manual calculations are also time-consuming and prone to arithmetic mistakes.

This project addresses the problem by providing an interactive simulator where students can enter processes, run scheduling algorithms, inspect a Gantt chart, and compare calculated performance metrics.

## 3. Objectives

- Demonstrate common CPU scheduling algorithms through an interactive desktop application.
- Accept process arrival time, burst time, and priority as input.
- Visualize execution order and CPU idle intervals using a Gantt chart.
- Calculate completion, turnaround, waiting, and response times.
- Compare scheduling algorithms using consistent input data.
- Provide test scenarios that help students verify and explain the results.

## 4. Scope and supported algorithms

The planned algorithms are:

| Algorithm | Scheduling type | Selection rule |
|---|---|---|
| FCFS | Non-preemptive | Earliest arrival first |
| SJF | Non-preemptive | Shortest burst among arrived processes |
| SRTF | Preemptive | Shortest remaining burst |
| Priority | Preemptive and non-preemptive | Highest priority among arrived processes |
| Round Robin | Preemptive | Ready-queue rotation using a time quantum |

**Priority convention:** lower numerical value means higher priority. The interface should state this convention clearly. Tie-breaking must be deterministic and documented (for example: arrival time, then original input order).

## 5. Operating Systems concepts used

- **Process:** a program in execution, represented by a process ID and scheduling attributes.
- **Arrival time:** time at which a process enters the ready queue.
- **Burst time:** total CPU time required by a process.
- **Ready queue:** processes that have arrived and are waiting for CPU time.
- **Preemption:** interruption of a running process so another process can use the CPU.
- **Context switch:** change from one running process to another. If context-switch overhead is not modelled, the simulator must state that it assumes zero switching cost.
- **CPU idle time:** time intervals during which no process is ready.
- **Scheduling metrics:** completion, turnaround, waiting, and response time.

## 6. Technology stack

- React: user interface components and application state.
- Vite: frontend development server and production build.
- Electron: Windows desktop window and packaging.
- JavaScript: scheduling algorithms and calculations.
- React Router: page navigation, if used.
- Lucide React: interface icons, if used.
- Recharts: comparison charts, if used.
- Local storage: preferences and simulation history, if implemented.

PostgreSQL and MySQL are not required for the initial local simulator. Do not add a database unless a later requirement needs shared or persistent structured records.

## 7. System requirements

**Development**
- Windows 10/11 (64-bit recommended).
- Node.js LTS and npm.
- Visual Studio Code or another code editor.
- Internet connection for initial package installation.

**End user**
- Windows computer compatible with the generated Electron installer.
- No Node.js installation should be required if the application is correctly packaged as a standalone installer.

## 8. Installation and run instructions

The exact commands must be confirmed against `package.json` in the final project.

Typical initial setup:

```bash
npm install
npm run electron:dev
```

Typical production build:

```bash
npm run build
```

If Electron packaging is configured (for example with electron-builder), use the exact packaging script defined in `package.json`, such as:

```bash
npm run dist
```

Do not assume `npm run dist` exists until the packaging dependency and script have been added and tested.

## 9. Application modules

1. **Dashboard:** summary cards and recent simulation information.
2. **Process Management:** add, edit, delete, clear, and load sample processes.
3. **Scheduling:** choose an algorithm and configure options such as Round Robin time quantum.
4. **Gantt Chart:** show process execution segments, start/end times, and idle periods.
5. **Results:** show per-process metrics and averages.
6. **Comparison:** run selected algorithms against the same process set and compare metrics.
7. **Settings:** theme and default options.
8. **History:** previously saved simulations, if persistence is implemented.

## 10. Scheduling formulas

For each process:

- **Completion Time (CT):** time at which the process finishes.
- **Turnaround Time (TAT):** `CT - Arrival Time`.
- **Waiting Time (WT):** `TAT - Burst Time`, assuming no additional I/O or blocking time is modelled.
- **Response Time (RT):** `First CPU Start Time - Arrival Time`.

Averages:

```text
Average WT  = Sum of all process waiting times / Number of processes
Average TAT = Sum of all process turnaround times / Number of processes
Average RT  = Sum of all process response times / Number of processes
```

CPU utilization over the measured interval:

```text
CPU Utilization = (Total Busy CPU Time / Total Simulation Time) × 100
```

The measurement interval should be stated consistently (normally from time 0 to the final completion time). Idle intervals must be included in total simulation time. If context-switch overhead is not modelled, busy time is the sum of process CPU execution segments.

## 11. How to use the application

1. Launch the desktop application.
2. Open Process Management.
3. Add processes with unique IDs, non-negative arrival times, positive burst times, and valid priorities.
4. Or load the provided sample dataset.
5. Open Scheduling and choose an algorithm.
6. Set the Round Robin time quantum when applicable.
7. Run the simulation.
8. Inspect the Gantt chart and process-wise results.
9. Open Comparison to evaluate algorithms using the same dataset.
10. Export or print results if those features are implemented.

## 12. Testing plan

Use the following scenarios and compare the application output with hand calculations:

| Test | Input/scenario | Expected check |
|---|---|---|
| T1 | One process, AT=0, BT=5 | CT=5, TAT=5, WT=0, RT=0 |
| T2 | Two processes with same arrival time | Tie-breaking is consistent and documented |
| T3 | A later-arriving process | CPU idle interval is shown if no process is ready |
| T4 | SRTF with a short job arriving during a long job | Running process is preempted when appropriate |
| T5 | Priority with different priorities | Lower numerical priority value runs first |
| T6 | Round Robin with quantum=2 | Ready queue rotates and unfinished jobs return to queue |
| T7 | Duplicate process ID | Input is rejected with a clear message |
| T8 | Negative arrival or zero burst | Invalid input is rejected |
| T9 | All algorithms on same dataset | Metrics are computed from each algorithm's actual timeline |
| T10 | Clear all processes | Table and dependent simulation state are cleared safely |

**Do not write that a test passed until it has actually been run on the completed application.** Record actual inputs, expected outputs, observed outputs, and pass/fail status in the final report.

## 13. Screenshots

Place genuine screenshots captured from the finished application in `docs/screenshots/`. Suggested filenames:

- `01-dashboard.png`
- `02-process-management.png`
- `03-algorithm-selection.png`
- `04-gantt-chart.png`
- `05-results.png`
- `06-algorithm-comparison.png`
- `07-settings-dark-light.png`

Do not use mockups or unrelated images as evidence of working functionality.

## 14. Limitations and assumptions

- The simulator models CPU scheduling, not a complete operating system.
- Unless explicitly implemented, it does not model I/O blocking, multiple CPU cores, process creation by the OS, or real context-switch overhead.
- Scheduling results depend on documented tie-breaking rules.
- CPU utilization depends on the measurement interval and whether overhead is included.
- The application is an educational simulator and does not change the host operating system's real scheduler.

## 15. Future improvements

Possible extensions include multi-core scheduling, context-switch overhead, I/O burst simulation, export to PDF, additional algorithms, and configurable scheduling policies.

## 16. References

1. Abraham Silberschatz, Peter B. Galvin, and Greg Gagne, *Operating System Concepts*, Wiley.
2. Official Node.js documentation: https://nodejs.org/docs/
3. React documentation: https://react.dev/
4. Electron documentation: https://www.electronjs.org/docs/latest/
5. Vite documentation: https://vite.dev/guide/

## 17. Academic submission checklist

- [ ] Complete source code included.
- [ ] Application launches successfully.
- [ ] Algorithms tested with recorded expected and observed results.
- [ ] README updated to match actual scripts and features.
- [ ] Genuine application screenshots inserted.
- [ ] Student names, registration numbers, and instructor details completed.
- [ ] 4–6 page report reviewed.
- [ ] 10–15 minute presentation rehearsed.
- [ ] External libraries and references acknowledged.
