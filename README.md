# Dynamic-Routing Mechanism Design in a Faulty Network

A Python simulation of routing in a network where routers and links can fail.
When a failure breaks the current route, the simulation finds another shortest
path from the source to the destination, if one exists.

The network has eight routers (A to H) and ten links. The source is router A
and the destination is router H. Routes are found with the NetworkX
`shortest_path` function, and all links have equal cost.

## Setup

You need Python 3, plus the NetworkX and Matplotlib packages. The steps below
install the packages in a virtual environment inside the project folder.

### Windows

1. Install Python 3 from [python.org](https://www.python.org/downloads/).
2. Open PowerShell and download the project:

   ```powershell
   git clone https://github.com/Harmanjotkaur01/Dynamic-Routing-Faulty-network.git
   cd Dynamic-Routing-Faulty-network
   ```

3. Create the virtual environment and install the packages:

   ```powershell
   python -m venv .venv
   .venv\Scripts\python -m pip install networkx matplotlib
   ```

4. Run a script:

   ```powershell
   .venv\Scripts\python dynamic_routing.py
   ```

### Linux (Debian/Ubuntu)

1. Open a terminal and install Python 3 and Git:

   ```bash
   sudo apt update
   sudo apt install python3 python3-venv git
   ```

2. Download the project:

   ```bash
   git clone https://github.com/Harmanjotkaur01/Dynamic-Routing-Faulty-network.git
   cd Dynamic-Routing-Faulty-network
   ```

3. Create the virtual environment and install the packages:

   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install networkx matplotlib
   ```

4. Run a script:

   ```bash
   .venv/bin/python dynamic_routing.py
   ```

### macOS

1. Install Python 3 from [python.org](https://www.python.org/downloads/).
2. Open Applications -> Utilities -> Terminal.
3. Follow Linux steps 2 to 4 above. If macOS asks to install the command line
   developer tools, accept, since they include Git.

If you do not have Git, download the ZIP from the GitHub page instead, extract
it, and open the terminal in the extracted folder.

## Scripts

Run any script the same way as `dynamic_routing.py` above. Scripts that save
images overwrite the existing image files of the same name.

| Script | What it does | Images saved |
|---|---|---|
| `dynamic_routing.py` | Finds a route, fails router D, and finds a new route | `before_failure.png`, `after_failure.png` |
| `random_failure.py` | Runs 10 rounds of random router and link failures with recovery | None |
| `performance_evaluation.py` | Runs 100 rounds and reports reliability and average path length | None |
| `network_visualization.py` | Draws the network before and after random failures | `original_network.png`, `random_failure_network.png` |
| `failure_comparison.py` | Compares reliability under four failure conditions, 1,000 rounds each | `failure_comparison.png` |

In every script except `dynamic_routing.py`, failures are random, so results
change between runs. Routers A and H never fail. `random_failure.py`,
`performance_evaluation.py`, and `network_visualization.py` use a 20% router
failure probability and a 10% link failure probability. In `random_failure.py`,
failed routers and links each have a 50% chance of recovering per round.

### Example Output

Output from `dynamic_routing.py`:

```text
BEFORE FAILURE
Path: A -> B -> D -> F -> H

Router D has failed!

AFTER FAILURE
Path: A -> C -> E -> F -> H

Simulation completed!
```

## Network Diagrams

The selected route is shown in green and failed routers are marked with a red X.

### Network Before Failure

![Network Before Failure](before_failure.png)

### Network After Router Failure

![Network After Failure](after_failure.png)

### Network With Random Failures

![Random Network Failures](random_failure_network.png)

## Network Reliability Comparison

The network was tested under four different failure conditions.
Each test included 1,000 simulation rounds. Reliability is the percentage of
rounds in which a working route from A to H existed.

| Router Failure | Link Failure | Reliability |
|---|---|---|
| 5% | 5% | 95.3% |
| 10% | 10% | 81.4% |
| 20% | 10% | 68.0% |
| 30% | 20% | 35.2% |

These figures are from one run of `failure_comparison.py`. A new run gives
slightly different values.

### Reliability Comparison Graph

![Network Reliability Comparison](failure_comparison.png)

### Results

The results show that network reliability decreases as router
and link failure probabilities increase.

At low failure rates, the network maintained a working route
in most simulation rounds.

At higher failure rates, finding an available route became
more difficult.
