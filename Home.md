# A kOS scripts tutorial for RP-0.
This a repository for my personal playthought of Kerbal Space Program
RP-0 mod. Is a tutorial style presentation for the different kind of missions
and how i automated them with kOS mod. The main objective of this repository is
to assist new players, also the corporation of existing players to grow this library.

### So what is in your installation?
A standard RP-0 installation through CKAN. You can find CKAN [here](https://github.com/KSP-CKAN/CKAN).
```
ckan install RealismOverhaul
ckan install RP-0
ckan install SovietEnginePack
ckan install kOS
```

## How to use
The scripts are found in three directories.
* boot : The place for boot files.
* lib : The main library scripts that mission files use.
* missions : I generally create a mission file for each *type* of mission.

To select the proper mission file you must tag the core part with the name of the mission. See example crafts for reference. (In a previous version i used two files, one more for launch vehicle, that is no longer needed).

Rocket names obey to the following scheme:
- Early sounding rockets: Astra
- Earth related: Gaia
- Moon: Selene
- Venus: Adonis
- Mars: Ares