When we built empirica experiments across operating systems (especially including OSX with Apple Silicon and Windows Subsystem on Linux), we ran into issues that were hardware-specific, motivating the need to introduce Docker into our experimental workflow. 

The current documentation on Empirica does not have any instructions to run a Dockerized version of the online game/experiment inside a container but we do need to do this so that hardware issues are no longer a challenge.  

<img width="1919" alt="Screenshot 2024-01-09 at 3 00 58 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/5d1e4a1a-7ec0-4fa6-ac6a-171536062ef5">

# List of Steps

1. [Launch a Docker container locally, I use VSCode to make life easier](https://learn.microsoft.com/en-us/visualstudio/docker/tutorials/docker-tutorial) 
* Install the required packages and software on the system.
* Run a container locally 

2. Connect a terminal to the container (I do thins via VSCode).
3. Install [Miniconda](https://docs.conda.io/projects/miniconda/en/latest/miniconda-install.html) inside the container and ensure you initialize the conda environment.
4. Create a conda environment for the system.
5. Install npm and use it to run the Empirica installation process as described in the [original instructions](https://docs.google.com/document/d/1h0MvtqK9ss_Yw3fcofB_j0B_T7V7GodYdjEjKUqiPws/edit)
6. You will need to create an SSH keypair to pull and push from Github
    $ ssh keygen
7. This key pair will needed to be manually added (with write access) to the [Github repository as a deploy key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
8. Pull the current version of the codebase and run the experiment
9. For npm errors you will need to debug version conflicts
10. If architecture is unsupported, that's that and Empirica will need you to try a different base image. I've tried x86_64, amd64, aarch64 so far across [debian](https://hub.docker.com/_/debian) (12.04, 10), [ubuntu](https://hub.docker.com/_/ubuntu) (22 LTS, 20), [javascript-node](https://hub.docker.com/_/microsoft-devcontainers-javascript-node), and various versions of [alpine](https://hub.docker.com/_/alpine?tab=tags), for lightweight images but it's not working out yet. 


## Triage (mainly so people can see what I've tried and hasn't worked)

<img width="634" alt="Screenshot 2024-01-22 at 8 39 50 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/6350488b-5f16-40f3-817f-288692aee67f">



   