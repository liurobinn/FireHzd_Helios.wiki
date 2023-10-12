# FireHzd_Helios WIKI

Welcome to the Wiki, please refer to this webpage as a resource on how to run experiments, maintain, and assemble the TVC Vehicle.

This wiki will be broken into a few sections by topic. Please see the following for more information:

* [Flight Computer Hardware](https://github.com/liurobinn/FireHzd_Helios/wiki/FireHzd_Helios-Hardware)
* [Flight Computer Software](https://github.com/liurobinn/FireHzd_Helios/wiki/FireHzd_Helios-Software)
* [Design Reviews](https://github.com/liurobinn/FireHzd_Helios/wiki/FireHzd_Helios-Reviews)
* [Acronyms and Tags](https://github.com/liurobinn/FireHzd_Helios/wiki/Acronyms-and-Tags)

## Project Standard Versions
- MATLAB: _R2022b_
- SolidWorks: _2022_

## Contributing to the Repository
* Follow Design Review practices (see link above)

### File names
* File names should in general use subsystem tags and then the file name. For example, a file for an arduino code file for controlling the thruster board microcontroller might be called `thr_tb_thruster_ctrl.ino` or `THR_TB_ctrl.c`.
* Place all files for a specific project into a self-contained directory, as far down the directory tree as reasonably possible. 
* Projects should go under their most accurate subsystem first, e.g. `SENS/IMU`, and then under either `sw` for software projects, `pcb` for PCB projects, etc.
* Revisions should be mentioned in README, title blocks, and comments, as well as in the directory name. E.g. `cmp_pbb_reva`.
* Some projects, such as PCBs, are considered subsystems themselves, and their name should reflect this. For example, the first revision of the IMU interface board is located under `ASTROS/subsystems/SENS/IMU/imu_i2b_reva`.
### Mechanical
* Every mechanical design CAD file should be well-documented with designer, date, and revision included.
### Electrical
* Every schematic should have a title block on the first page with RE, date, general description, etc.
### Software
* Make sure that each code file has a comment at the top detailing the author/RE name/email, date, and a general description of the file.
* Each project or experiment must have a `README.md` that contains REs, emails, and a general description of the project or experiment. 
  * If it is a Simulink or other experiment, the README should also contain experiment steps and data collection methods. Be concise, but incorporate everything needed to re-run the experiment.
  * FINAL data collected should either be stored with the experiment files, or the README should contain links/steps to access the experiment data. Only store data/results that are used. Other iterations of data should be kept locally so as to not pollute the repo.

## Contributing to the Wiki

Maintaining this wiki is an important part of working on this project. That said, the information, schematics, and workflows documented here have been developed and tested over the course of many semesters, not all of which were documented. Thus, many additions are needed. 

**_IMPORTANT:_** If you create a page in this wiki, make sure that it is linked to from a parent page and contains a link to its parent page. (#no_headless_nodes_people)

Please contact the project maintainers before making edits:

* Robin Liu: cliu794@gatech.edu
