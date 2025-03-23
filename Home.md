## Installation
### Windows
Download the .zip-file from the [latest release](https://github.com/Zange10/ksp-ro-tools/releases) and extract it (to a location of your choice). Now you can run the application using the `KSP-Tools.exe` inside the `bin/` folder. On initial startup you might need to tell windows that this application is save to run.

### Linux
Download the .tar.gz-file from the latest release and extract it (to a location of your choice). To be able to run, the packages for [GTK3](https://www.gtk.org/docs/installations/linux/) and [SQLite3](https://www.sqlite.org/index.html) need to be installed. You can run the application using the `KSP-Tools` executable inside the `bin/` directory.

### Solar System using Ephemeris Data
If you would like to use the solar system's ephemeris data (this might be recommended if you use Principia), download `solar_system_ephem.cfg` and move it to the `Celestial_Systems` folder. On initial startup, the ephemeris data will be retrieved from [JPL's Horizon API](https://ssd.jpl.nasa.gov/horizons/app.html#/) and stored in the `Ephemerides` folder (created automatically; this may take a while, just wait).

## About this tool
First and foremost, this tool is a fun learning experience for me and it has been on and off for the past couple of years. I started developing this tool to make my life easier in KSP-RP1. Initially it started out as a rocket launch simulation program for analysis of launchers regarding their capabilities and optimal launch profiles and also included a small calculator for simple dv-transfer estimates (e.g. Hohmann).

After some time I also added a planner for interplanetary transfers and a mission manager for my space missions (because I always forgot what e.g. Ares 3 was supposed to do at Mars) and a mission trajectory planner for mission dv-cost estimates is already planned. There may be tools already available which have similar functionalities, but I wanted to try it myself to learn some stuff (and I learned a lot already).

And because most tools for analysis of interplanetary transfers using swing-by maneuvers are either not very efficient or are too constraint, I decided to make at least the interplanetary transfer planner accessible.