At start of growth season, $N_{r,x,m,p,z}$ has probability of molting $prM(r,x,m,p,z)$, which splits
$N_{r,x,m,p,z}$ into molting ($mN_{r,x,m,p,z}$) and non-molting ($nN_{r,x,m,p,z}$) components, where 

$$\begin{pmatrix}
   {mN_{r,x,m,p,z}=prM(r,x,m,p,z) \cdot N_{r,x,m,p,z}}     &  (molting) \\
   {nN_{r,x,m,p,z}=(1-prM(r,x,m,p,z)) \cdot N_{r,x,m,p,z}} &  (non-molting)
\end{pmatrix}$$

The non-molting component $nN_{r,x,m,p,z}$ should have $p->max(p+1,p_max)$ (i.e., post-molt (st)age is incremented, up to the accumulator (st)age):
$$nN_{r,x,m,p'=max(p+1,p_max),z} = nN_{r,x,m,p,z}$$

If the molt-to-maturity (e.g. $m=immature->mature$) depends on pre-molt size, its probability, $prM2M(r,x,m,p,z)$, should be applied now to molting animals to split $mN_{r,x,m,p,z}$ into 

$$imN_{r,x,m,p,z} = (1-prM2M(r,x,m,p,z)) \cdot mN_{r,x,m,p,z}$$ 

and 

$$mmN_{r,x,m,p,z} = prM2M(r,x,m,p,z) \cdot mN_{r,x,m,p,z}$$

The molting components then undergo growth as a block-diagonal with non-zero transitions possible only
for $z_row <= z_column$ (i.e., post-molt size) AND ${r,x,m,p}_row == {r,x,m,p}_column$, followed
by p->post-molt age 0.

If the molt-to-maturity molt depends on post-molt size, it would be evaluated now on molted crab
(e.g., $m=immature-> mature$).
