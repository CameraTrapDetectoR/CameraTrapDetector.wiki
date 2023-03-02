CameraTrapDetectoR can be installed and used in a high performance computing (HPC) environment. Use of these resources takes advantage of the additional speed, computational power, and data storage in an HPC system and frees computational resources on the researcher's local machine. This tutorial assumes you have some familiarity with accessing and using the HPC resources available to you.

## Install
If you are using CameraTrapDetectoR in an HPC environment, you will need to perform some additional steps for proper installation. We've tried to provide a thorough step-by-step manual to make the installation process as easy as possible; we think the extra time upfront is worth the effort!
  
1. Write an .Renviron file that updates your package libraries inside your project directory, such as the following:
```
R_LIBS = '/path/to/project/directory/R/lib'
R_LIBS_SITE = '/path/to/project/directory/R/lib'
R_LIBS_USER = '/path/to/project/directory/R/lib'
R_USER_CACHE_DIR = '/path/to/project/directory/R/.cache'
``` 
Make sure to set your cache directory, since this will house downloaded model weights.  

2. Launch an interactive RStudio Server session with R >=4.1.0 to install most dependencies.
3. Check that your .Renviron file is configured properly by running the command: `.libPaths()` - you should see the path you entered in Step 1.
4. Install the devtools package: `install.packages("devtools")`  
5. Download the following source package files (.tar.gz file extensions) and move them into your R library folder: [udunits2](https://cran.r-project.org/web/packages/udunits2/index.html), [rlang v1.0.6](https://cran.r-project.org/web/packages/rlang/index.html), [lifecycle v1.0.3](https://cran.r-project.org/web/packages/lifecycle/index.html), [pkgload v1.3.2](https://cran.r-project.org/web/packages/pkgload/index.html). 
6. Install the rest of the dependency 2packages from source by selecting the Tools menu > Install Packages > Install from = Package Archive File > Browse > navigate to your R library > select the packages from Step 4. You will have to install one at a time.
7. Install the other dependency packages package from the console or menu. R console command: 
```install.packages(c('torchvision', 'torch', 'torchvisionlib','shiny', 'shinyFiles', 'shinyBS', 
                    'shinyjs', 'rappdirs', 'fs', 'operators', 'exifr', 'googledrive'))``` 
or select Tools menu > Install Packages > Install from = Repository > start typing package name > Enter.  
8. Get all relevant torch software by running this command in the R console:  
```
library(torch)
```

9. You will need to separately build the magick package (to visualize detection bounding boxes) which is a wrapper to the ImageMagick package. Download [ImageMagick.tar.gz](https://imagemagick.org/script/advanced-linux-installation.php) and move it into your R library. Enter the shell and follow the commands below:

```
$ cd /path/to/project/R/lib     # navigate to your R lib
$ tar xvzf ImageMagick.tar.gz   # unpack the ImageMagick package
$ cd ImageMagick-7.1.0-62       # enter the ImageMagick directory; may need to update version depending on your install
$ ./configure --prefix=/project/dir/R/lib/magick LDFLAGS='-L/project/dir/R/lib'     # configure your install

$ make                          # Install package
$ make install 

$ export PKG_CONFIG_PATH=/project/dir/R/lib/magick/lib/pkgconfig     # set configuration and lib paths
$ export LD_LIBRARY_PATH=/project/dir/R/lib/magick/lib

$ cd                                                                 # navigate back to home directory
$ module load git                                                    # load git
$ git clone https://github.com/ropensci/magick                       # download source code for R package
$ module load r/4.2                                                  # load R

```
Make sure you navigate to the parent library directory that houses the previously updated R packages. You will be prompted to agree to creating the environment in an exiting location and to accept some new package downloads - review this list to confirm your version of R is >=4.1. Accept both prompts.

Once your mamba environment has been created with the r-magick package, activate an R session inside this environment as follows:  

```
$ source activate /path/to/project/R/lib
(/path/to/project/R/lib)$ R
```
You can check that you have all the prerequisite packages, specifically magick, installed with the command: `installed.packages()` 

8. Install CameraTrapDetectoR with the command: `devtools::install_github("CameraTrapDetectoR/CameraTrapDetectoR")`


You should now be able to run CameraTrapDetectoR in your remote environment!  

## Usage
First, [install CameraTrapDetectoR](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/wiki/Installation#install-for-remote-instance) in your remote environment. Once you have tested that the model runs, navigate to the directory where you are storing your R packages (this should be the same path you set for your R_LIBS variable in the .Renviron file). 

In the CameraTrapDetectoR directory, you should see a folder named **remote_instance**. Inside this folder are two files to help you run the model:  
  
* **deploy_hpc.sh** is a template bash shell script file for submitting a run of CameraTrapDetectoR as a batch job to an HPC system. The user will update the *#SBATCH* arguments in accordance with allocations specific to their system and project. The user will also change the directories specified to point to the R script they wish to run. You may want to move or copy this file to the directory where you keep other .sh files or another easily accessible place, such as your home directory.  

* **deploy_model_hpc.R** is an R script set up to accept user arguments for `deploy_model` directly from the command line or in your **deploy_hpc.sh** script file. You may want to move this file to an easily accessible place, but do not edit the contents of the file. You will specify the same [function arguments](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/wiki/Function-Arguments) after the `Rscript` command in your updated **deploy_hpc.sh** file. To access command line options for this script, run the following command: `Rscript deploy_model_hpc.R --help`.  

If you run into any errors, please [submit an issue](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/issues) to help us improve this aspect of the package.
