## Group 1:
* SEIRHD model (R = removed which includes alive or dead but still infected; D = dead and still infected and relevant)
* Cummunity/hospital/burial have different transfer rates

## Group 2:
* Method of transfer (coughing vs. fluid)
* Probability of transfer (if I touch your fluid, will I get Ebola?)
* Population size/density
* Amount of travel (length of time, destinations, local travel, mode of travel)
* Connectedness (physical proximity)
* Length of time Ebola remains in deceased
* Rate of recovery
* Rate of death (natural and infected)
* Rate of diagnosis (and accuracy)
* Rate of hospitalization
* Capacity of hospital
* Wealth, local government
* Interaction with infected animals (and possibly rate of infection for animals)
* Household size
* "Belief" rate
* Cleanliness
* International help
* Following protocols
* Access to healthcare, lack of ambulances

***
## Assumptions
* Consider only 3 countries, consider as 1 region
* Timeline: from December 2013
* Scale: weeks or days?
* Not considering natural death, because our simulation is for a short/ instantaneous period

***
## Stocks/ Compartments 
* S: Susceptible, healthy people without Ebola
* E: Exposed, people with the virus, but cannot transmit the disease, do not present symptoms
* I: Infected, people with the virus, and can transmit it
* R: Removed, recovered people/ died and buried.
* H: Hospitalized, people with the virus in the hospital. NEED TO DEFINE!
* F: Funeral/ buried, people with the virus who died and can transmit it

***
## Flow rates
* S --> E = beta_I.S.I + beta_H.S.H + beta_F.S.H
* E --> I = E/T,  T: incubation period
* I --> F = gamma_I: mortality rate
* I --> R = lambda_I: recovery rate
* I --> H = alpha: hospitalization rate
* H --> F = gamma_H: mortality rate
* H --> R = lambda_H: 

***
## Variables/Rates reported

[Modeling the Impact of Interventions on an Epidemic of Ebola in Sierra Leone and Liberia](http://currents.plos.org/outbreaks/article/obk-14-0043-modeling-the-impact-of-interventions-on-an-epidemic-of-ebola-in-sierra-leone-and-liberia/): 
Contact rate (community, hospital, funeral), incubation period, time until hospitalization, etc. **LOOK TABLE 1 AND FIG 1**

[Understanding the dynamics of Ebola epidemics](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2870608/pdf/S0950268806007217a.pdf): Similar to our model, variables and flow rates.

[Ebola Models] (https://wiki.eclipse.org/Ebola_Models): Ebola model in another online tool, has the variables and flow rates
