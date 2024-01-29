#### [Recording Available!](https://bostonu.zoom.us/rec/share/VjDK6B5sgZcoSfMWO8eY5zX2JOphLt1rWjuHrdpbyAp4eIIikt_DKCFOzmGKwoM.ejTG-D9ArJZnBkBv) -- Password on the Slack channel in pinned messages on #python-data-analysis.

When we run`empirica export` in the production environment, there is a segfault error that occurs most likely because empirica relies on some libraries for data export that is not available / compatible with the libraries on the server.

```
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=0xc457ed]
```

This means that we have to manually fix up the data before we can rely on Empirica's (honestly, excellent!) [data export functionalities](https://docs.empirica.ly/guides/managing-the-data) However, there is a way we can export that data locally and create a set of files to analyze.

### Instructions to Fix the tajriba.json export to CSV files not working on production server

1. Download the tajriba.json files locally and save them
2. Take an existing empirica experiment with the same configuration (the treatments.yaml will become very important to match to the actual experiment because they define experimental conditions that we cannot assume empirica export won't rely on). 
3. Go to the `.empirica/local/tajriba.json` file and replace it with the `tajriba.json` file that you downloaded. Save a copy of the file you are replacing just in case you need it later.
4. Now from the experiment root folder (i.e. the folder that you have `.empirica/` folder in), run the `empirica export` command.

Here is what it should look like:

<img width="1249" alt="Screenshot 2024-01-29 at 1 54 11 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/c6c6cfcd-3026-40fb-87bf-da7330ca14b4">

The files that this will create will be in a zipped folder also in the experiment root directory called `default-experiment-<some date timestamp>.zip`

When you unzip this folder you should be able to see the following files:

<img width="920" alt="Screenshot 2024-01-29 at 1 56 32 PM" src="https://github.com/Digital-Information-Research-Lab/marketplace-experiments/assets/13250132/a7dde8ca-03e0-43be-b7d8-208e7d7d6516">

Congrats, you've saved yourself a ton of work. Consider donating to Empirica!

P.S. If this doesn't work, contact Swapneel because the issue is likely because of incorrect headers and formatting of your tajriba.json file. He has previously edited these files and used those successfully in `empirica export` in the same manner listed above. So just be sure to check for e.g. JSON formatting validity using services like [here](https://jsonformatter.curiousconcept.com) or [here](https://jsonformatter.org/json-pretty-print) 