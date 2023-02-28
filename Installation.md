## Installation
Run the following lines of code in your R console to install CameraTrapDetectoR:  
```
if (!require('devtools')) install.packages('devtools')  
devtools::install_github("CameraTrapDetectoR/CameraTrapDetectoR")
```
Agree to update all necessary packages. 

## Install from Source
If you could not install package from github, follow these instructions to install from source

### Download CameraTrapDetectoR
This [link](https://github.com/CameraTrapDetectoR/CameraTrapDetectoR/blob/main/CameraTrapDetectoR_0.3.0.zip) holds the latest version of the package. DO NOT unzip this folder. 

### Install dependencies
Copy this code and paste it into your console. It will install all necessary R packages
```
install_dependencies <-function(packages=c('torchvision', 'torch', 'magick', 'googledrive', 'shiny', 
                                           'shinyFiles', 'shinyBS', 'shinyjs', 'rappdirs', 'fs', 
                                           'sf', 'operators', 'torchvisionlib', 'exifr')) {
  cat(paste0("checking package installation on this computer"))
  libs<-unlist(list(packages))
  req<-unlist(lapply(libs,require,character.only=TRUE))
  need<-libs[req==FALSE]
  
  if(length(need)>0){ 
    cat(paste0("The packages: ", need, "\n Need to be installed. Installing them now.\n"))
    utils::install.packages(need)
    lapply(need,require,character.only=TRUE)
  } else{
    cat("All necessary packages are installed on this computer. Proceed.\n")
  }
}
install_dependencies()
```

### Install CameraTrapDetectoR from source
- In RStudio, Click on `Packages`, then click `Install` (just below and to the left of `Packages`)
- In the install menu, click on the arrow by `Install From`
- Click on `Package Achive File`
- Click `Browse` and navigate to the zip file that you just downloaded. 
- click `install`

## Install for remote instance  
  
If you are using CameraTrapDetectoR in an HPC environment, you may need to perform some additional steps for proper installation.  
1. Write an .Renviron file that updates your package libraries inside your project directory, such as the following:
```
R_LIBS = '/path/to/project/directory/R/lib'
R_LIBS_SITE = '/path/to/project/directory/R/lib'
R_LIBS_USER = '/path/to/project/directory/R/lib'
R_USER_CACHE_DIR = '/path/to/project/directory/R/.cache'
``` 
Make sure to set your cache directory, since this will house downloaded model weights.  

2. Launch R >=4.1.0 from your project directory
3. Try the basic installation instructions. Depending on on your existing R environment, you may need to update some additional packages. Follow the instructions to install from source for packages listed in your traceback should an error occur. During testing in a R 4.2.0 environment, these are the packages we had to update by installing from source in an interactive RStudio session: [udunits2](https://cran.r-project.org/web/packages/udunits2/index.html), [rlang v1.0.6](https://cran.r-project.org/web/packages/rlang/index.html), [lifecycle v1.0.3](https://cran.r-project.org/web/packages/lifecycle/index.html), [pkgload v1.3.2](https://cran.r-project.org/web/packages/pkgload/index.html).
    * Note: if you need to install CameraTrapDetectoR or other packages from source, use *.tar.gz* files instead of *.zip* files   
4. Follow these instructions to build the `magick` package from source. During testing, we found conventional installation worked when running RStudio remotely, but not when running CameraTrapDetectoR through a batch job or in the console:
    * Download [ImageMagick.tar.gz](https://imagemagick.org/script/advanced-linux-installation.php) and move it into your R library on HPC
    * In the command line, navigate to that library and follow the code below:  

``` 
tar xvzf ImageMagick.tar.gz    # unpack the source package  
cd ImageMagick-7.1.0-62        # navigate to unpacked folder; last two numbers may change depending on your version. check script output
./configure --prefix=/path/to/R/lib/magick LDFLAGS='-L/path/to/R/lib/'   # Configure your installation to inside your project directory R lib

make                           # install ImageMagick
make install

export PKG_CONFIG_PATH=/path/to/R/lib/magick/lib/pkgconfig
export LD_LIBRARY_PATH=/path/to/R/lib/magick/lib

cd ..                          # navigate back to R lib dir
module load git                # load git module if not already loaded
git clone https://github.com/ropensci/magick   # clone repo to allow R to find ImageMagick
module load r/4.2              # load r module if not already loaded
R CMD INSTALL magick           

```

5. Load CameraTrapDetectoR with the following code: `library(CameraTrapDetectoR)`. Respond "Yes" to the prompt to download additional torch software.
6. Initiate a test model run to confirm model weights will download. We needed to remove and reinstall `gargle` in order for CameraTrapDetectoR to recognize credentials linking to model weight files.  

You should now be able to run CameraTrapDetectoR in your remote environment!  

## Troubleshooting  
### Update R  
You need to be running R version 4.1 or higher for this package to work. If you are unsure of your R version, type `R.Version()` into the console. Update if necessary.  

### Force install
Currently, if 32-bit and 64-bit versions of R are installed, it seems devtools tries to build for both of them. This yields a `loading failed for 'i386'` error. To force building the package for your currently running R version use the INSTALL_opts argument of install_github:
```
devtools::install_github("CameraTrapDetectoR/CameraTrapDetectoR", INSTALL_opts=c("--no-multiarch"))
```
  
### Install Microsoft Visual C++ on Windows operating systems  
You can [install Microsoft Visual C++ from here](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022). It is free and allows the deep learning packages to work on Windows computers. It is installed like normal software, just follow the guidance in the prompts