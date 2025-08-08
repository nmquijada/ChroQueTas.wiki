If you reached this page it is because you successfully run ChroQueTas and you get some results... Good!  

Let's see how one of the output files (`ChroQueTaS.AMR_summary.txt`) looks like for one of the *Candida albicans* genomes from the `test_dataset`, SRR13587609, and one of the tested proteins, `Cyp51`:
Protein | Fragment | Position reference | AA reference | AA query | Fungicide resistance
:-----: | :-----: | :-----: | :-----: | :-----: | :-----:
Cyp51 | 1 | 114 | A | S | Clotrimazole(3/NA),Fluconazole(2/-3),Isavuconazole(3/NA),Itraconazole(2/NA),Posaconazole(NA/-3),Voriconazole(2/NA)
Cyp51 | 1 | 257 | Y | H | Clotrimazole(3/NA),Fluconazole(2/NA),Isavuconazole(3/NA),Itraconazole(2/NA),Posaconazole(2/NA),Voriconazole(2/NA)

<br>

So, 2 mutations related with AMR in Cyp51, A114S and Y257H, OK.  

For each mutation there can be one or several antifungals for which the resistance has been associated with resistance in the past. For each antigungal, e.g. `Clotrimazole(3/NA)`, it appears two numbers (or an `NA`) between brackets separated by a `/`. These values represent the **confidence score**, that assesses the degree of evidence that supports their role in drug resistance. The number in the left side of the `/` is the highest positive confidence score while the one on the right side is the highest negative confidence score.  

- A **positive confidence score** denotes mutations reported to confer resistance
- A **negative confidence score** relates to mutations reported in susceptible strains
- The <ins>**lowest</ins> the positive confidence score is**, the <ins>**strongest**</ins> the evidence for the contribution of the mutation to cause resistance. This is, 1 is the strongest and 8 being the weakest evidence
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
NA | Absence of a positive confidence score report
Negative scores (-) | Any confidence score where the mutation was found not to cause resistance using the approach of the corresponding positive score.