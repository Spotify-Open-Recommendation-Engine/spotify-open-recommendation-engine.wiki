Here's how I set up my environment on MacOS. Based on steps outlined in the [Learn Py4Web](https://learn-py4web.github.io/) docs and [installation video](https://drive.google.com/file/d/1y8ZS__6LiFTeTCSoqRkPSOQLZSxf9y9d/view).

## Anaconda

### Anaconda: install
- Download the CLI installer from the [Anaconda](https://www.anaconda.com/products/individual#Downloads) website
- In terminal:
  > `chmod +x Anaconda3-2021.05-MacOSX-x86_64.sh`
    - (or whatever the executable's name is)
  

  > `./Anaconda3-2021.05-MacOSX-x86_64.sh`
    - run the CLI installer
  - ... finish the installation in terminal (read license agreement, type "yes" a couple times)

### Anaconda: set up an environment
- In terminal:
  > `conda create --name cse115a python=3.8` 
    - create an environment named cse115a with python 3.8
  
  > `conda activate cse115a` 
    - activate the environment

## py4web

### py4web: install
- In terminal (and *in your Anaconda environment*:)
  > `pip install py4web` 
    - install py4web via pip
 
  > `which py4web` 
    - verifies that py4web is installed & accessible on the env's PATH

### py4web: setup
- Create an `apps/` directory
  - Clone the repo (`spotify-open-recommendation-engine`) *inside* the `apps/` directory

- In terminal (same directory level as `apps/`):
  > `py4web setup apps`

  > `py4web set_password`

  > `py4web run apps`
    - runs local server on `localhost:8000`
    - ctrl+c to quit

### py4web: testing locally
- If you haven't already, run:
  > `py4web run apps`

- Go to `http://localhost:8000/_dashboard`
  - Enter your password from the `py4web set_password` step earlier
  - yay!

- To exit a venv:
  > `conda deactivate`
