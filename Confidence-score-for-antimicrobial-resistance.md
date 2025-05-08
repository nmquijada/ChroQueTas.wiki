*\*Under development*

For each mutation or group of mutations, we assigned a "confidence score" that assesses the degree of evidence that supports their role in drug resistance:  
 
- A **positive confidence score** denotes mutations reported to confer resistance
- A **negative confidence score** relates to mutations reported in susceptible strains
- A **low positive confidence score** indicates that the evidence for the contribution of the mutation to resistance is **strong**, with 1 being the strongest and 8 being the weakest
- Similarly for negative scores, the evidence of susceptibility is stronger for -1 than -8

<br>

Confidence score | Description
:--------------: | :------------------------------------------------------------------:
1 | The mutation was created in the same susceptible species background and effect on resistance was confirmed by measurements.
2 | The mutation was created in the same gene but expressed in another species with potentially non endogenous level of expression and effect on resistance was confirmed by experimental measurements.
3 | The effect of the mutation was quantified by bulk competition assays such as Deep Mutational Scanning.
4 | The mutation was identified by experimental evolution where its high frequency in independent replicates suggests it causes resistance.
5 | The deletion of the gene causes resistance.
6 | The overexpression or duplication of the gene causes resistance.
7 | Significant association between the mutation and resistance in a population as determined by GWAS (or other population-based association such as QTL or classical genetics).
8 | The mutation was identified in a 'natural' strain (e.g. a clinical isolate) that is resistant but without any further validations.
Negative scores (-) | Any confidence score where the mutation was found not to cause resistance using the approach of the corresponding positive score.