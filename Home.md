Welcome to the ZIPPY wiki!

**For new users**, begin with the package readme.  After that, take a look at the expanded tutorial and the list of implemented modules.  Then take a look at the example workflows in the repo.  Once you've compiled some workflows, take a look at the advanced parameters features and the complete params file syntax to learn more!

**For developers**, check out the section on how to implement new ZIPPY modules

**To find the ZIPPY code**, it is currently in the 'zippy' directory.  The most important files are:
- zippy.py (Runs a workflow)
- make_params.py ('Compiles' a list of stages into a full workflow json.)
- modular_runner.py  (Contains the current set of modules)
- params.py (Helper object for handling parameters)