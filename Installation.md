Installation of imlui consists of two steps:

1. Install [R](https://cran.r-project.org/)
2. Install IMLUI by entering the following commands in an R session:
   ```R
   install.packages("devtools")
   devtools::install_github("toscm/imlui")
   imlui::create_startmenu_entry() # windows only
   ```

See [[Usage]] for details on how to start the IMLUI webapp after Installation.
