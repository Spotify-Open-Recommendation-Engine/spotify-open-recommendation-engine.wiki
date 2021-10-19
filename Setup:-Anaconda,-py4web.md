Here's how I set up my environment on MacOS. Based on steps outlined in the [Learn Py4Web](https://learn-py4web.github.io/) docs.

## Anaconda

### Anaconda: install
- Downloaded the CLI installer from the [Anaconda](https://www.anaconda.com/products/individual#Downloads) website
- In terminal:
  - `chmod +x Anaconda3-2021.05-MacOSX-x86_64.sh`
  - `./Anaconda3-2021.05-MacOSX-x86_64.sh`
  - ... finish the installation in terminal (read license agreement, type "yes" a couple times)

### Anaconda: set up an environment
- In terminal:
  - `conda create --name cse115a python=3.8` 
    - create an environment named cse115a with python 3.8
  - `conda activate cse115a` 
    - activate the environment

## py4web

### py4web: install
- In terminal (and *in your Anaconda environment*:)
  - `pip install py4web` 
    - install py4web via pip
  - `which py4web` 
    - verifies that py4web is installed & accessible on the env's PATH
