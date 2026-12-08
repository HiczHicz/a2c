# Advantage Actor-Critic (A2C) 

Implementation of Advantage Actor-Critic (A2C with GAE & multiprocessing) on LunarLander-v2. In addition comparing Advantage Actor-Critic with DQN, and Monte-Carlo REINFORCE on CartPole-v1. 

## Contents

| Notebook | Environment | Algorithms | Key Features |
| :--- | :--- | :--- | :--- |
| `a2c_lunarlander.ipynb` | `LunarLander-v2` | A2C | 8 parallel workers, GAE, entropy bonus, 5-seed evaluation, statistics plots, GIF |
| `reinforce_dqn_a2c_cartpole-v2.ipynb` | `CartPole-v1` | REINFORCE, DQN, A2C | Custom reward wrappers (`DiscountedCartPole`, `MCCartPole`), comparison plots, GIF |

## Running the Code
Note: Running this code requires **Docker** to use the pre-configured container from [mimoralea/gdrl](https://github.com/mimoralea/gdrl).

0. Clone this repository into the container workspace.

   git clone https://github.com/HiczHicz/a2c.git

   cd a2c

2. Pull the gdrl image

   docker pull mimoralea/gdrl:v0.14

4. Spin up a container (with open Docker on your device).

   On Mac or Linux:

    docker run -it --rm --name moj_a2c -p 8899:8888 -v "$(pwd):/mnt/notebooks" mimoralea/gdrl:v0.14 jupyter notebook --ip=0.0.0.0 --notebook-dir=/mnt/notebooks --NotebookApp.config_file=/dev/null --NotebookApp.token=1234
    
    On Windows:
    
    docker run -it --rm --name moj_a2c -p 8899:8888 -v "${PWD}:/mnt/notebooks" mimoralea/gdrl:v0.14 jupyter notebook --ip=0.0.0.0 --notebook-dir=/mnt/notebooks --NotebookApp.config_file=/dev/null --NotebookApp.token=1234
        
    Open a browser and go to the URL shown in the terminal (likely to be: http://localhost:8888). The password is: gdrl. You can also use link with token already (likely http://127.0.0.1:8899/?token=1234) with the same password.

  5. Run the Jupyter notebooks to reproduce training logs and agent demos.

For more instructions: [mimoralea/gdrl](https://github.com/mimoralea/gdrl)

## Credits

Codebase structure based on [mimoralea/gdrl](https://github.com/mimoralea/gdrl) (*Grokking Deep Reinforcement Learning*).
Codebase uses docker container from [mimoralea/gdrl](https://github.com/mimoralea/gdrl). 


