Recruitment, $R_{y,s,c}$ is the addition of a new pseudocohort to the model population in year $y$ during season $s$ across population categories $c$. It is regarded as an instantaneous process that occurs at the end of season in which it occurs. Several options to parameterize $R_{y,s,c}$ are (will be) implemented: density-independent 

# Fully-separable, density-independent

This option parameterizes recruitment as a combination of three separable process: 1. $R_{y,s}$, a "bulk" time series giving total recruitment in year $y$ and season $s$ across all population categories $c$; 2. $P(c^{'})$, a hierarchy of proportions across population categories $c^{'}$ other than size; and 3) $prZ_{z_{c^{'}}}$, a distribution of proportions across sizes $z$ in category $c^{'}$. In terms of its components, 

$$R_{y,s,c} = R_{y,s} \cdot P(c^{'}) \cdot prZ_{z_{c^{'}}}$$

where $c$ represents the addition of size classes $z$ to $c^{'}$.

## Bulk time series

The "bulk" time series $R_{y,s}$

## Proportions across population categories

The proportions across categories $P_{c^{'}}$

## Size structure

The size structure (i.e., proportions across size) of recruitment for a given population category $c^{'}$, $prZ_{z_{c^{'}}}$, 
is modeled as a truncated Gamma distribution, parameterized by mean size $\bar{z_{c^{'}}}$, width $w_{c^{'}}$, and max size $z_{c^{'}}^{max}$:

$$prZ_{z_{c^{'}}} = Gamma(\alpha=\over{\bar{z_{c^{'}}},w_{c^{'}}^2},\theta=\over{w_{c^{'}}^2,\bar{z_{c^{'}}})$$