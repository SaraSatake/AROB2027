# Environmental Memory in Collective Foraging: From Individual Information Use to Shared Benefits

Environment-mediated communication, commonly associated with stigmergy, allows individuals to respond to traces of previous activities in a shared environment. In this work, we represent such information as environmental memory (EM) and investigate how its persistence and heterogeneous individual responses relate to foraging outcomes. Using an Agent-Based Model (ABM) of hominin foraging, we progressively examine homogeneous populations, introduce agents with different sensitivities to EM, and incorporate food sharing. Our results indicate that greater EM persistence and more frequent selections of EM-marked cells do not necessarily correspond to better individual foraging outcomes. In heterogeneous populations, differences in EM sensitivity were reflected in interactions with environmental traces but did not consistently translate into differences in caloric intake. Furthermore, the magnitude and distribution of caloric gains from food sharing varied across population compositions and EM volatility conditions. These gains reflect the immediate effects of resource redistribution rather than additional resource acquisition attributable to EM. Overall, our findings suggest that the advantages of following environmental information are context-dependent and that individual foraging performance alone provides an incomplete understanding of resource distribution within social populations.

# Simulation example

![Simulation of the hominin foraging model](Images/simulation.gif)

## Visualization controls

While the simulation window is open, press the **Spacebar** to see the visualization of environmental memory (EM).


# Hominin Foraging Model

This project runs an agent-based model of hominin foraging. The simulation is executed through `run_debug.py`, which receives the experiment configuration as positional arguments in the terminal.

## Requirements

- Python `3`
- Mesa `2.3.4`
- Pygame `2.6.1`

With the virtual environment activated, install the Python dependencies with:

```bash
python -m pip install "mesa==2.4.0" pygame
```

## Running a simulation

The script expects **13 positional arguments**, in this exact order:

```text
days_to_run clockDay evaporation EM-Volatility(mu) followers explorers plantsA plantsB plantsC plantsD nests hyenas crocodiles
```

Example:

```bash
python3 run_debug.py 90 720 10 0.1 10 10 50 50 50 50 20 0 0 > output.txt
```

This command runs the model for 90 days and saves its standard output to `output.txt`.


## Parameters

| Position | Variable | Description | Example |
| --- | --- | --- | --- |
| 1 | `days_to_run` | Number of simulated days. | `90` |
| 2 | `clockDay` | Number of simulation clock steps per day. | `720` |
| 3 | `evaporation` | Pheromone evaporation parameter used by the model. | `10` |
| 4 | `EM-Volatility(mu)` | Enviromental Memory Volatility(mu) | `0.1` |
| 5 | `followers` | Initial number of Follower hominins. | `10` |
| 6 | `explorers` | Initial number of Explorer hominins. | `10` |
| 7 | `plantsA` | Initial number of plant resources of type A. | `50` |
| 8 | `plantsB` | Initial number of plant resources of type B. | `50` |
| 9 | `plantsC` | Initial number of plant resources of type C. | `50` |
| 10 | `plantsD` | Initial number of plant resources of type D. | `50` |
| 11 | `nests` | Initial number of nests. | `20` |
| 12 | `hyenas` | Initial number of hyenas. Use `0` to disable them. | `0` |
| 13 | `crocodiles` | Initial number of crocodiles. Use `0` to disable them. | `0` |

The default map path and grid dimensions are currently defined in `run_debug.py`:

```python
HominidsModel(10, 10, path="MapsCsv/basicMapWaterHole100x100.csv", ...)
```

## Results

The simulation output files associated with this paper are available here:

[Download the simulation results](https://drive.google.com/file/d/1mmtq9R6Rvkbl6nuWxz0tVrxbkgmGE3gf/view?usp=sharing)

📝 License

This project is under the [MIT](./LICENSE) license.


