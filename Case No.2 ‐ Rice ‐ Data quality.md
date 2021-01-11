### 1 | Case information 
| Case No.2 |  |
| ------ | ------ |
| Species | Oryza sativa; IR64 |
| Leaf age | 28-day old plant; fully expanded 6th true leaf |
| Growth condition| growth chamber; ambient condition|
| Date | July 2019 |
| Publication | unpublished |

### 2 | Issues   
- We found that the SDs of estimated parameters from this replication are significantly larger than the rest replications.
- There seems to be quite big error in the data from the plots of measured curves v.s. predicted curves. Quantitatively, taoA and taoyii outputed in section 2.4 of notebook represent the error of data estimated by FvCB_JAGS.       
<img src="images/case2_rice_predictcurves.png" width="500" height="500">  

### 3 | Diagnosis  
- Possibly the leaf hasn't reached a steady state when logging the data, or it is caused by the Licor machine.

### 4 | Possible Solution
- Take another replication. If it's because of the steady state, set a longer waiting time.