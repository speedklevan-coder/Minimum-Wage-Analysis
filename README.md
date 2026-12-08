# Minimum-Wage-Analysis

# Project Title
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026
## Project Overview
For my final project in my Coding for Economics and Analytics class I analyzed the effect on employment in fast-food restaurants between two neighboring states when one state increases its minimum wage while the other state does not. The two states I studied in my analysis were New Jersey, who increased its minimum wage in 1992, and Pennsylvannia, who did not. This topic is rather significant as currently there is debate between economists and policymakers over whether a higher minimum wage is beneficial for the economy, as the tradeoff between the minimum wage level and the number of available positions in the labor market is rather intricate and complex.
## Data and Methodology
For our data we are using Card and Krueger’s original public.dat survey which provides employment data for 410 fast-food restaurants across 3 regions in New Jersey and 2 regions in eastern Pennsylvania. The main parameters we are studying from the public.dat dataset include each restaurant's number of full-time employees, managers, and part-time employees before and after the wage increase. We calculated the number of FTE workers before and after the minimum wage increase for each restaurant in each state. This allows us to determine the effect of the minimum wage increase on fast-food employment in both Pennsylvania and New Jersey in 1992.
## My Contribution
For the extention upon my baseline anaylsis I wanted to investigate the possible issue of higher wages in New Jersey incentivized Pennsylvania workers to move to New Jersey. In order to implement this extension and to investigate this issue, I decided to look at the change in FTE workers per restaurant for both Pennsylvania regions in the public.dat dataset which are pa1, representing restaurants in northeastern Philadelphia, and pa2, representing restaurants in the Easton area and other regions. In order to determine calculations for both regions, I created a new function called "calculate_did_new" that follows the same format as the previous function "calculate_did" and that recreates the "paired" table from our original analysis. I then created two new variables "did_pa1" and "did_pa2" which calculate the difference in the change in FTE workers per restaurant between New Jersey and each respective Pennsylvania region. I also analyzed a population density map of New Jersey based on the 2000 census which indicated that the pa1 region directly borders densely populated cities in western New Jersey, while the pa2 region directly borders far more sparsely populated cities in northwestern New Jersey.
## Results
The results were that restaurants in northeast Philadelphia lost 3.868 FTE workers on average, giving a DiD of 4.334, and that restaurants in the Easton area and all other regions lost 0.97 workers on average, giving a DiD of 1.436. 
## Conclusions and Limitations
My conclusion is that employment at New Jersey fast-food restaurants increased following the minimum wage increase in 1992 while employment at Pennsylvania restaurants decreased as New Jersey locations gained 0.467 FTE workers on average while Pennsylvania locations lost -2.283 FTE workers on average. We can also assume, but not definitively condlude, that the large difference in the change in employment between pa1 and pa2 and the overall increase in employment in New Jersey were both likely influenced by a significant number of workers in pa1 moving to New Jersey. Limitations to my analysis include: the assumption of parallel trends between the two states; the fact that our dataset does not track whether workers migrated between states following the wage increase; and our population density map is based on data collected 8 years after the wage increase.
## Project Resources
- [Jupyter Notebook](insert-notebook-URL)
- [Original Project](insert-original-project-URL)
- [Data Source](insert-data-source-URL)
This project was completed as part of ECON 3015A
at California Polytechnic State University.
