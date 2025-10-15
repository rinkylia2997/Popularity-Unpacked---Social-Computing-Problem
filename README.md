Project team members:

Joshua Powell (jwpowel5)
Kandarp Patel (kpatel44)
Rinky Abraham (rabraha)


This program will use a knowledge base to track agent interactions in a simulated environment.
Agents are either content creators or content consumers.
Agent types are introvert, extrovert, and ambivert. Each agent has traits/parameters associated with it. 
Each trait/parameter has a score associated with it.
The results of the simulation are displayed via multiple different graphics/visuals.

We have included a knowledge base that is referred to as a KB. That KB is inside a file called knowledge_base.csv. This file is required to be in the same location as the Jupyter Notebook file to be found successfully using the current code structure. You can alter the code with a different path to the file if needed.

There is a requirements.txt that has all of the libraries needed in order to run the program.
Use pip -r install requirements.txt

We use Jupyter Notebooks for this simulation.

This simulation has a few simulation configurations that can be tweaked in the code. Here are a few:

scenario_weights = {
    "likability": 0.1,
    "duration": 0.3,
    "depth": 0.3,
    "value_alignment": 0.3
}

This part of the code gives weights to certain attributes and metrics. Adjusting these can lead to different outcomes.


sim_setup_obj = SocialMediaSimulation(
    num_creators=100,
    num_consumers=5000,
    scenario_weights=scenario_weights,
    knowledge_base=kb_dict_final
)

This is the object that is used to setup the simulation. Each simulation run will use this object's parameters to set up the simulation run. The num_creators parameter is set to 100 currently and the num_consumers is set to 5000. So, each run of the simulation will have 100 creators and 5000 consumers.

agg_results = run_multi_sim(sim_setup_obj, 100)

This part of the code is used to fetch the aggregated results from the simulation run. By default we pass 100 to the run_multi_sim function, which tells it to run the simulation 100 times. You can adjust this as needed.
