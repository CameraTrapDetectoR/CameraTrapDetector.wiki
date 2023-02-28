CameraTrapDetectoR can be installed and used in a high performance computing (HPC) environment. Use of these resources takes advantage of the additional speed, computational power, and data storage in an HPC system and frees computational resources on the researcher's local machine. This tutorial assumes you have some familiarity with accessing and using the HPC resources available to you.

First, [install CameraTrapDetectoR](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/wiki/Installation#install-for-remote-instance) in your remote environment. Once you have tested that the model runs, navigate to the directory where you are storing your R packages (this should be the same path you set for your R_LIBS variable in the .Renviron file). 

In the CameraTrapDetectoR directory, you should see a folder named **remote_instance**. Inside this folder are two files to help you run the model:  
  
* **deploy_hpc.sh** is a template bash shell script file for submitting a run of CameraTrapDetectoR as a batch job to an HPC system. The user will update the *#SBATCH* arguments in accordance with allocations specific to their system and project. The user will also change the directories specified to point to the R script they wish to run. You may want to move or copy this file to the directory where you keep other .sh files or another easily accessible place, such as your home directory.  

* **deploy_model_hpc.R** is an R script set up to accept user arguments for `deploy_model` directly from the command line or in your **deploy_hpc.sh** script file. You may want to move this file to an easily accessible place, but do not edit the contents of the file. You will specify the same [function arguments](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/wiki/Function-Arguments) after the `Rscript` command in your updated **deploy_hpc.sh** file. To access command line options for this script, run the following command: `Rscript deploy_model_hpc.R --help`.  

If you run into any errors, please [submit an issue](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/issues) to help us improve this aspect of the package.
