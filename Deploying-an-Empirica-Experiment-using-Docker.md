When we built empirica experiments across operating systems (especially including OSX with Apple Silicon and Windows Subsystem on Linux), we ran into issues that were hardware-specific, motivating the need to introduce Docker into our experimental workflow. 

The current documentation on Empirica does not have any instructions to run a Dockerized version of the online game/experiment inside a container but we do need to do this so that hardware issues are no longer a challenge.  

<img width="1919" alt="Screenshot 2024-01-09 at 3 00 58 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/5d1e4a1a-7ec0-4fa6-ac6a-171536062ef5">

# List of Steps

1. [Launch a Docker container locally, I use VSCode to make life easier](https://learn.microsoft.com/en-us/visualstudio/docker/tutorials/docker-tutorial) <br/>
    a. Install the required packages and software on the system.
    b. Run a container locally 
2. Connect a terminal to the container
3. Install Miniconda inside the container
4. Install npm and use it to run the Empirica installation process as described in the original instructions Google Doc
   