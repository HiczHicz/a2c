We use docker container from https://github.com/mimoralea/gdrl. 

# Running the code

### Clone this repo:
git clone https://github.com/HiczHicz/a2c.git
cd a2c

### Pull the gdrl image with:
docker pull mimoralea/gdrl:v0.14

### Spin up a container (with open Docker on your device):
On Mac or Linux:

docker run -it --rm --name moj_a2c -p 8899:8888 -v "$(pwd):/mnt/notebooks" mimoralea/gdrl:v0.14 jupyter notebook --ip=0.0.0.0 --notebook-dir=/mnt/notebooks --NotebookApp.config_file=/dev/null --NotebookApp.token=1234

On Windows:

docker run -it --rm --name moj_a2c -p 8899:8888 -v "${PWD}:/mnt/notebooks" mimoralea/gdrl:v0.14 jupyter notebook --ip=0.0.0.0 --notebook-dir=/mnt/notebooks --NotebookApp.config_file=/dev/null --NotebookApp.token=1234

NOTE: Use nvidia-docker or add --gpus all after --rm to the command, if you are using a GPU.

Open a browser and go to the URL shown in the terminal (likely to be: http://localhost:8888). The password is: gdrl. You can also use link with token already (likely http://127.0.0.1:8899/?token=1234) with the same password.

## For further instructions and more about the topic you can go: https://github.com/mimoralea/gdrl.
