CHIMBLE is designed to minimise reliance upon other R packages. All it should require is the [Rcpp package](https://cran.r-project.org/web/packages/Rcpp/news.html). Rcpp 1.0.3 was the version tested. 

You'll need to compile the CHIMBLE Rcpp code using a C++ compiler. OS X (and probably Linux), include all the tools needed (Xcode for OS X). However for Windows you'll need to find a C++ compiler.

The following code is used to compile the CHIMBLERcpp library.

```    rm(list=ls()) #Clears any other data
    library(Rcpp) #Load Rcpp library
    setwd("CHIMBLE 2/Modules") #Set the working directory to the code directory 
    compileAttributes(pkgdir = "CHIMBLERcpp") #Start compile
    system("R CMD build CHIMBLERcpp")
    system("R CMD install CHIMBLERcpp_1.0.tar.gz")
    library(CHIMBLERcpp) #Load the new Library
```

CHIMBLE is designed to be dragged and dropped onto R using the standard R program. This process can automatically establish the working directory for the duration of the model run. You can probably also run CHIMBLE through programs like R Studio, but you'll need to set your working directories appropriately.