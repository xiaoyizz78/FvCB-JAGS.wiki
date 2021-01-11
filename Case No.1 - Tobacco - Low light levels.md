### Case information 
| Case No.1 |  |
| ------ | ------ |
| Species | Nicotiana tabacum |
| Leaf age | N.A. |
| Growth condition| N.A.|
| Date | May 2020 |
| Publication | unpublished |

### Issues
##### Issue (1)
Estimated J[2], i.e. J corresponds to 300PPFD, does not converge in the traceplot. In another word, it varies between the intial prior range.  
[[images/case1_tobacco_traceplot.png]]  

##### Issue (2)
Observe bifurcation of predicted curves based on FvCB_JAGS estimation.  
[[images/case1_tobacco_predictcurves.png]]  

### Diagnosis
- For this specific tobacco leaf, An-Ci curve under 300PPFD is not RuBP regeneration-limited. 
- An-Ci data under 300PPFD is explanable under Rubisco limitation, therefore J[2] becomes unidentifiable.
- Bifurcation essentially indicates the random guess of Bayesian estimation to the limitation status of data points.

### Possible Solution
- Select lower light levels for these tobacco leaves.
