### Modeling the propagation of social response during a disease outbreak
http://rsif.royalsocietypublishing.org/content/royinterface/12/104/20141105.full.pdf  
* Perceived risk (and hence reaction) may be inflated from actual risk.
* 

## Christian Gunning

* [Insight Maker: A general-purpose tool for web-based modeling & simulation](http://www.sciencedirect.com/science/article/pii/S1569190X14000513)

This paper contains an extraordinarily good high-level overviews of the "art" of building dynamic simulations. It describes the relative merits of ODE based versus agent based simulations, and includes an overview of optimization, sensitivity analysis, and stochasticity in dynamical simulations.  It's discussion of trade-offs is particularly good.  Check out the figures in the first few pages!

While reading this paper, I kept wishing that I'd had Insight Maker during my undergraduate or graduate course work as a tool to build simple simulations (I did use similar tools that were closed source, inflexible, and poorly written - no fun at all).  I see value in Insight Maker both as an educational tool, and as a rapid prototyping tool to allow rapid model exploration.

The Insight Maker designers have clearly done their homework - all design decisions are clearly explained and thoroughly justified, with the end goal of providing maximum flexibility to the maximum number of users.  Engine is written in pure HTML, CSS, and ECMAScript (aka javascript, henceforth JS).  Extensive browser optimization of JS means that execution speed is also very fast, perhaps approaching python.  User code can also be written in JS, allowing arbitrarily complex models.  A simple Euler ODE solver is built in, as are standard probability distribution functions.

* [The 2014 Ebola Outbreak: International and
U.S. Responses (pdf)](http://digital.library.unt.edu/ark:/67531/metadc463435/m1/1/high_res_d/R43697_2014Aug26.pdf)

This is a report prepared by the Library of Congress especially for Congress. It contains a high level overview of the socioeconomic background of the affected African countries, including health systems, geography, and transportation.  It also includes a summary of aid organization intervention.   Very nice summary figures, highly recommended to look over.

***


# Anzhelika Lyubenko
I. http://www.bbc.com/news/world-africa-26835233
has nice graphic for an intro how ebola virus works and general info symptoms etc. Mostly, Wayne's TED Talk covers this 


II. Novack S. Four Reasons Why This Ebola Outbreak Is Different. National Journal. Retrieved on July 14, 2015 from  http://www.nationaljournal.com/health-care/four-reasons-why-this-ebola-outbreak-is-different-20140808
Contributing Reasons:
1. This is the first time an Ebola outbreak has occurred in West African countries. 
2. There is tremendous mistrust of nontraditional or Western medicine in these areas. 
3. This is the first time an outbreak has spread to city centers.
4. The response has not kept up with the virus.

III.J. LEGRAND et al (2007). Understanding the dynamics of Ebola epidemics. Epidemiology and Infection, 135, pp 610-621. doi:10.1017/S0950268806007217. Retrieved on July 14, 2015 from http://journals.cambridge.org/download.php?file=%2FHYG%2FHYG135_04%2FS0950268806007217a.pdf&code=c9879b3e6caf3a1f8a9e7b504bdd5319
- Ebola was discovered in 1976 and we have seen 14 outbreaks since then; 7 of these confirmed reported outbreaks were since 2000. 
- Reservoirs: fruit bats (not well studied).
- Vaccines and preventive measures: being developed.
- Incubation period 1-2 weeks.
- Symptoms: fever, asthenia, diarrhea, abdominal pain, headache, arthralgia, myalgia, sore throat, dysphagia, conjunctivitis.
- On average, 10 days after onset the infected dies.
- Survivors experience asthenia, hearing loss, ocular signs.
- Recovery: 2 weeks to 2 months after onset of symptoms.
- Spread: direct contact with body fluids of alive or dead primates (including humans)
- This paper also has data (pulled from other papers) of number of cases and case fatality ratio for all 14 recorded outbreaks of Ebola
- Previous research mentions compartmental model and chain binomial model; both estimate R0, basic reproduction number (one has the value of 1.34; another the value of 3.65)
- Contribution of this paper: R0 is different based on the setting so let us consider burial, hospital and community transitions so we can see how to better prevent the spread of the disease. Estimate to be 2.7 (.5c/2.6,.4/.01h,1.8/.1b). After intervention R0 became .4 and .3
- Use Stochastic Compartmental Model
- Preventive Measures for previous outbreaks:
-- burials are done by Red Cross
-- isolation 
-- gloves distributed to households
-- education
- Model included S,E(exposed to virus no symptoms), I(symptomatic), H(hospitalized), F(dead ebolians who still transmit the disease), R(cured or dead of other causes, dead of Ebola and buried)
- Simulation: draw a time from exponential distribution with parameter lambda_i for each transition. The transition that happens is the one that has a min value to occurrence. These parameters were estimated from data or drawn from the literature.
- After intervention, spread thru community reduced to 88 percent of its value and 12 percent for a different study. (Burial and Hospital seem to be simulated/assumed later)
- Played with varying: -- time to intervention, -- hospitalization rate, -- efficacy of isolation, -- efficacy of intervention during burial
- Epidemic size is affected by time to intervention, hospitalization rate, mean time between onset and hospitalization 
- unique set of parameters can lead to epidemics of various sizes
- considered homogeneous interaction; not household, no social network. Claim no data available. I believe it :)

* [Network Class Final Paper from Stanford Students ](http://web.stanford.edu/class/cs224w/projects/cs224w-45-final.pdf)

# Emily Meissen
### Ebola virus: from discovery to vaccine (2003)
http://www.nature.com/nri/journal/v3/n8/full/nri1154.html  
Brief history of Ebola from 1976. Mentions the different strains/species that have appeared over the years (up to 2003). Probably has some other stuff I didn't read.

### Ebola Outbreak Killed 5000 Gorillas (2006)
http://www.sciencemag.org/content/314/5805/1564?intcmp=collection-ebola  
Gives an example of the apes/gorillas dying from Ebola -- similarly high fatality rate to humans.

### Fruit bats as reservoirs of Ebola virus (2005)
http://www.nature.com/nature/journal/v438/n7068/abs/438575a.html  
Captured animals to look for an Ebola virus carrier -- identified 3 bat species.

### The ecology of Ebola virus (2007)
http://www.sciencedirect.com/science/article/pii/S0966842X07001503  
Didn't read it, but short and sweet.

### Emergence of Zaire Ebola Virus Disease in Guinea (2014)
http://www.nejm.org/doi/full/10.1056/NEJMoa1404505  
The emergence of a *new* Ebola strain in Guinea. Different strains appear to have different fatality rates (see my first link as well, page 1). Discusses the beginning events of March 2014. Assumed started from an animal and chained transmissions from human to human since December 2013. Tested 20 patients in March 2014 for the virus. "Potential reservoirs of EBOV, fruit bats..., are present in large parts of West Africa." 

# Hsuan-Wei Wayne Lee 

### Modeling the 2014 Ebola Virus Epidemic (2015)
http://currents.plos.org/outbreaks/article/modeling-the-2014-ebola-virus-epidemic-agent-based-simulations-temporal-analysis-and-future-predictions-for-liberia-and-sierra-leone/

1. Agent-based simulation:
An agent-­based model to investigate the epidemic dynamics of Ebola virus disease (EVD) in Liberia and Sierra Leone from May 27 to December 21, 2014
2. Agents can be in one of the following six discrete states:Susceptible (S) , Exposed ￼(E) , Infected ￼(I) , Dead of the disease but not yet buried ￼(DI) , and Dead of the disease and safely buried ￼(DB), Recovered (R). 
3. Use Watts and Strogatz small world network
4. Equation free approach
5. Monte Carlo method

### Modeling the Impact of Interventions on an Epidemic of Ebola in Sierra Leone and Liberia (2014)
http://currents.plos.org/outbreaks/article/obk-14-0043-modeling-the-impact-of-interventions-on-an-epidemic-of-ebola-in-sierra-leone-and-liberia/ 

1. Data from Liberia and Sierra Leone to parameterize a mathematical model of Ebola 
2. Six compartments model: Susceptible (S), Exposed (E), Infectious (I), Hospitalized (F), Funeral (F) – indicating transmission from handling a diseased patient’s body, and Recovered/Removed (R).
3. Model forecasts until Dec. 31, 2014 show an increasingly severe epidemic with no sign of having reached a peak

### WHO Ebola Situation Reports (up to date)
http://apps.who.int/ebola/ebola-situation-reports

### The Path of the Ebola Virus Outbreak (Video)
https://www.youtube.com/watch?v=1AKsmo6NlOg

### What we know (and don't know) about Ebola (TED-Ed video)
https://www.youtube.com/watch?v=UMMwgvLmN-M

# Yuhang Ma
### Spatiotemporal spread of the 2014 outbreak of Ebola virus disease in Liberia and the effectiveness of non-pharmaceutical interventions: a computational modelling analysis (2015)

http://www.thelancet.com/pdfs/journals/laninf/PIIS1473-3099%2814%2971074-6.pdf

This is a spatial agent-based model calibrated with a Markov chain Monte Carlo approach. It estimates Ebola virus transmission parameters and investigate the effectiveness of interventions such as availability of Ebola treatment units, safe burials procedures, and household protection kits, by Random-walk Metropolis-Hastings Sampling.

Data: the WHO situation reports and the Liberian Ministry of Health and Social Welfare situation
reports

### Assessing the impact of travel restrictions on international spread of the 2014 West African Ebola epidemic (2014)

http://www.eurosurveillance.org/images/dynamic/EE/V19N42/art20936.pdf

To assess the effect of travel restrictions on the risk of case importation, the paper compared the international spread of the EVD epidemic obtained from numerical simulations of the Global Epidemic and Mobility Model(GLEAM) with and without the travel reductions. 

### A Model of the 2014 Ebola Epidemic in West Africa with Contact Tracing (2015)

http://currents.plos.org/outbreaks/article/a-model-of-the-2014-ebola-epidemic-in-west-africa-with-contact-tracing-2/

The model uses classical SEIR Model but includes some unique features, e.g. the rates of transmission to susceptibles from both infectious cases and improperly handled deceased cases, the rates of reporting and isolating these cases, and the rates of recovery and mortality for these cases.

***
#Daniela Velez-Rendon
* [Ebola Virus Disease in West Africa — The First 9 Months of the Epidemic and Forward Projections]
(http://www.nejm.org/doi/full/10.1056/NEJMoa1411100)

###Introduction:
Ebola virus disease (EVD): spreads through contact with the body fluids of symptomatic patients. Can be stop by early diagnosis, isolation, care, infection control and safe burial.

Diagnosis:
a)	High fever + contact with suspected, probable or confirmed Ebola case
b)	High fever and at least 3 symptoms (headache, vomiting, anorexia or loss of appetite, diarrhea, lethargy, stomach pain, aching muscles or joints, difficulty swallowing, breathing difficulties or hiccupping)
c)	Unexplainable bleeding
d)	Unexplained death cause

Dec. 2013: Began EVD in Guinea
Mar 23/14: Outbreak in Guinea
Aug. 8/ 14: Public Health Emergency of international concern 

### Methods:
- Sept 14/14: 4507 probable and confirmed cases 2296 deaths in Guinea, Liberia, Nigeria, Senegal and Sierra Leone.
- Goal: To analyze 3343 confirmed and 667 probable Ebola cases
- Case fatality rate: % of fatal EVD cases among reported cases with a known definitive clinical outcome
- Time periods:
1)Incubation period: time between infection and the onset of the symptoms
2) Interval from symptom onset to hospitalization (indicative of infectious period in community)
3) Interval from hospital admission to death
4) Interval from hospital admission to discharge
5) Serial interval: the interval between disease onset in an index case patient and disease onset in a person infected by that index case patient; and the generation time, which is the time between infection in an index case patient and infection in a patient infected by that index case patient (required to estimate the reproduction number, or R, of the epidemic).

-	Ro: Average number of secondary cases that arise when one primary case is introduced into an uninfected population
-	Ro> 1 --> Infection may spread in the population and rate of spread is higher with increasingly Ro values
-	Doubling time: Estimated on the basis of the reproduction number and serial interval
-	After exponential growth (infection is established)  # of people at risk decrease from max Ro to a smaller net reproduction number Rt
-	Rt < 1 --> Infection cannot be sustained.


###Results:
- Age: 14 to 44 (Male: 49.9%, fatality rate: 70.8%)
- Incubation period: 11.4 days and Serial interval: 15.3 days, both of them were similar to previous outbreaks.
- Initial period: Exponential growth
Ro:  G = 1.71, L = 1.83, SL = 2.02
R:   G = 1.81, L = 1.51, SL = 1.38
Doubling times: G = 15.7, L = 23.6, SL = 30.2
Assuming no change by Nov. 2/14, cumulative cases: confirmed + probable: G = 5740, L = 9890, SL = 5000

###Conclusion:
- Rapid dissemination of the infection -->  Guinea, Liberia and Sierra Leone are highly interconnected, high cross-border traffic at the epicenter and easy connections by road between rural towns and villages and between densely populated national capitals.
- Without drastic improvements in control measurements, the number of cases of/ deaths from EVD are expected to continue increasing from hundreds to thousands per week in the coming months

***


#Nara Yoon
Link: http://onlinelibrary.wiley.com/doi/10.1111/j.1541-0420.2006.00609.x/full

## Summary
### Modeling setup
1. Difference system of susceptable (S), exposed (E), infected (I), recovered (R) compartments with N=S+E+I+R.
1. Time interval: h=1 day
1. Random transition rates. (S->E (B), E->I (C), E->R (D))
-Under the assumption that all individuals in the same compartment have the same probability of transition, binomial distribution is used.
-B~bin(S(t),P(t)), C~bin(E(t),Pc), D~bin(I(t),Pr)
1. Transition rates (P(t),Pc,Pr)
-Under the assumption that an individual spends in a compartment is exponentially distributed with average value (1/L), transition rate is 1-exp(-h/L)
- P(t)=1-exp[-beta(t)I(t)/N h], Pc=1-exp[-rho h], Pr=1-exp[-gamma h] where 1/rho, 1/gamma are the mean incubation rate and the mean infectious period respectively.
1. transmission and treatment design by beta(t)
-beta(t) is constant (beta_0) up to the time point when the control measures are introduced and after that decays exponentially with decay rate, q.

### Used data
Daily count of ebola cses and death for 138 days collected from a region where a treatment (like protective clothes, active surveilliance, community education) has been implemented at 70th day.

### Parameter calibration and validation
1. Unknown parameters: {beta0, q, rho, gamma}
1. MLE and MCMC with different initialization are used and compared. 
1. Low sensitivity on initial values.
1. Good validation on simulated infection spread compared to data