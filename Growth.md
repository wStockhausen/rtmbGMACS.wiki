At the start of a growth season, $N_{r,x,m,p,z}$ has probability of molting $prM(r,x,m,p,z)$, which splits
$N_{r,x,m,p,z}$ into molting ($mN_{r,x,m,p,z}$) and non-molting ($nN_{r,x,m,p,z}$) components, where 

$$\begin{array}{ll}
   {mN_{r,x,m,p,z}=prM(r,x,m,p,z) \cdot N_{r,x,m,p,z}}     &  \text{(molting)} \\
   {nN_{r,x,m,p,z}=(1-prM(r,x,m,p,z)) \cdot N_{r,x,m,p,z}} &  \text{(non-molting)}
\end{array}$$

The non-molting component $nN_{r,x,m,p,z}$ should have $p \to max(p+1,p_{max})$ (i.e., post-molt (st)age is incremented, up to the accumulator (st)age):

$$\begin{array}{l}
nN_{r,x,m,p'=0,z}^+ = 0 \\
nN_{r,x,m,p'=max(p+1,p_{max}),z}^+ = nN_{r,x,m,p,z}
\end{array}$$

If a molt-to-maturity (e.g. $m=\text{ immature} \to \text{mature}$) is included in the model and it depends on pre-molt size, its probability, $prM2M(r,x,m \to m',p,z)$, should be applied now to molting animals to account for the change in maturity state

$$\begin{array}{ll}
{mN_{r,x,m,p,z}^+  = prM2M(r,x,m \to m,p,z)) \cdot mN_{r,x,m,p,z}} & m = \text{immature or already mature} \\ 
{mN_{r,x,m',p,z}^+ = prM2M(r,x,m \to m',p,z) \cdot mN_{r,x,m,p,z}} & m= \text{immature, }m'=\text{mature})
\end{array}$$

where 

$$prM2M(r,x,m \to m,p,z)=1-\sum_{m' \ne m} prM2M(r,x,m \to m',p,z)$$ 

If a molt-to-maturity is not included in the model, or it depends on post-molt size, then $mN_{r,x,m,p,z}^+=mN_{r,x,m,p,z}$

Growth of the molting components is then accounted for using a block-diagonal matrix with non-zero transitions possible only for $z_{row: pre-molt} \le z_{column: post-molt}$ _and_ $\lbrack r,x,m,p \rbrack_{row} = \lbrack r,x,m,p \rbrack_{column}$, followed by $p \to \text{ post-molt age 0}$ as follows:

$$mN_{r,x,m,p,z_{column}}^{++} = \sum_{z_{row}} prGr(r,x,m,p,z_{column},z_{row}) \cdot mN_{r,x,m,p,z_{row}}^+$$

If the molt-to-maturity depends on post-molt size, rather than pre-molt size, it would be evaluated now on molted crab as above.

Finally, the two components of N (non-molted, molted) are recombined as N:

$$N_{r,x,m,p,z}^+ = nN_{r,x,m,p,z}^+ + mN_{r,x,m,p,z}^{++}$$
