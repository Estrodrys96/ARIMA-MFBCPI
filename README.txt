README
Name: Esteban Rodriguez Yepes
Project Title: ARIMA Modelling and Forecasting of the British Consumer Prices Index
Date: 12 April 2025

This text file has been made to orientate readers to orientate themselves whilst examining this project.

This project was built in 3 parts:
1) Data Formatting, done in Microsoft Excel
2) Data Processing, done in RStudio
3) Report Building, done in TeXstudio

*PART 1:

There are two Excel files used for this part, cpi_change_data.xls, and boe_parameters_for_mpc_arima.xlsx. Both of these data sets can be opened and checked using Microsoft Excel, and they are meant to remain unaltered, as their only purpose is to be loaded into RStudio for data processing. These two files should be held in the same folder as the RStudio files working directory. Folders should ideally be created for the following path, changing the user name of course, to use as work directory for these files: C:/Users/username/Desktop/#### - Data/R.

*PART 2:

There are four RStudio files used in this part: ####_ARIMA_MAIN.Rmd, ####_2005_2025_BOE_FANPLOTS.Rmd, ####_ARIMA_UNCERTAINTY.Rmd, and ####_ARIMA_SKEW.Rmd. Each of these markdown files can be run independent of the other markdown files, and all should be held in the same working directory folder as the Excel data sets. Ideally, the work directory should be as follows: C:/Users/username/Desktop/#### - Data/R. An additional folder inside of the R folder, 2005_2025_fanplots, and an additional folder inside of the 2005_2025_fanplots folder should be created, to store the chapter 5 graphs and the graphs that the boe_fanchart_timeline_2005_2025.mp4 file is made of.

Each of these markdown files contributes to code of different parts of the main pdf report, namely:

1)####_ARIMA_MAIN.Rmd: This file contains code, in order from top to bottom, for the entire Section 3, subsection 4.1, and the entire section 5,

2)####_2005_2025_BOE_FANPLOTS.Rmd: This file contains code that produces the 81 graphs that consist the 2005 to 2025 fan plot timeline video (mp4) used during the May viva voce, to illustrate the evolution of BoE forecast uncertainty throughout the years, compared to our ARIMA forecast,

3)####_ARIMA_UNCERTAINTY.Rmd: This file contains code, in order from top to bottom, for the entire subsection 4.2. It is very similar to the first markdown file, and

4)####_ARIMA_SKEW.Rmd: his file contains code, in order from top to bottom, for the entire subsection 4.3. It is very similar to the first and third markdown file.



