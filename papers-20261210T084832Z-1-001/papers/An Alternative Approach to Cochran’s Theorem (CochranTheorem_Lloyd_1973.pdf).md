# An Alternative Approach to Cochran’s Theorem

**Lloyd Fisher**, *The American Statistician* 27(3), 109, June 1973. [Library PDF](../../Finance/CochranTheorem_Lloyd_1973.pdf). The JSTOR cover precedes the single printed page. The contribution is a geometric proof that starts from arbitrary functions of projections. The Gaussian sum-of-squares result follows as a special case.

## Why this matters

Nested factor regressions and tests on estimated betas often partition the same observed returns into fitted and residual components. Exact finite-sample tests require that these components consume separate Gaussian degrees of freedom. Fisher shows how an accounting identity for squared lengths together with a rank budget forces that separation. The proof provides a practical way to distinguish exact independence from the uncorrelatedness or approximate independence one might have after changing the regression's error model.

## Geometric result and proof

Let $S_i$ be subspaces of Euclidean $\mathbb R^n$, of dimensions $d_i$ with $\sum_i d_i\le n$. Write $P_i$ for the orthogonal projection onto $S_i$. Suppose real-valued functions $f_i$ satisfy $f_i(0)=0$ and
$
\|v\|^2=\sum_i f_i(P_i v)\quad\text{for every }v\in\mathbb R^n.
$
The functions need no regularity, quadratic structure, or assumed signs. Fisher proves that the dimensions sum to $n$, the subspaces are mutually orthogonal, and $f_i(x)=\|x\|^2$ for $x\in S_i$. Inputs outside $S_i$ never enter the identity and remain unrestricted.

The span of all $S_i$ has to be $\mathbb R^n$. A nonzero vector perpendicular to that span would give zero in every term on the right. Thus $n\le\dim(\sum_i S_i)\le\sum_i d_i\le n$. Next combine $S_2,\ldots,S_r$ into their span $T$. Its projection $P_T$ satisfies $P_iP_T=P_i$ for $i\ge2$, so their combined contribution is the function $x\mapsto\sum_{i\ge2}f_i(P_i x)$ of $P_Tv$. This gives the same hypotheses for the pair $(S_1,T)$, since $d_1+\dim T\le\sum_i d_i$. Applying the two-space proof in turn to each individual subspace and the span of the others yields pairwise orthogonality.

For two subspaces, let $W=S_1^\perp$. Its dimension is $n-d_1=d_2$. The printed equation $n-n_2=\dim S_2$ in the sentence defining $W_2$ is a typographical slip. The restriction of $P_2$ to $W$ is injective because a member of $W$ projected to zero by $P_2$ has norm zero by the identity. Equal dimensions make the restriction bijective. If $x\in S_2$, let $w$ be its unique preimage in $W$. Then $f_2(x)=\|w\|^2\ge0$. Interchanging the roles implies $f_1\ge0$ on $S_1$.

If $W\ne S_2$, choose $w\in W\setminus S_2$. Orthogonal projection strictly reduces its squared norm. Yet evaluating the decomposition at $P_2w$ gives
$
\|P_2w\|^2 = f_1(P_1P_2w)+f_2(P_2w)
\ge f_2(P_2w)=\|w\|^2.
$
This is a contradiction. Hence $S_2=W$, and the inverse preimage map is the identity on $S_2$. The same reasoning recovers each $f_i$ as the square of the relevant projected norm. Positivity is deduced before it is used in the strict-contraction argument.

## From projection geometry to a regression test

For symmetric matrices $A_i$ with $\sum_i A_i=I$ and $\sum_i\operatorname{rank}(A_i)\le n$, use $S_i=\operatorname{im}(A_i)$ and $f_i(x)=x^\top A_i x$. Symmetry implies $S_i^\perp=\ker(A_i)$, so $v^\top A_i v$ depends only on $P_i v$. The result forces $A_i=P_i$, as can be checked by polarization, and $A_iA_j=0$ for $i\ne j$. For Gaussian $v\sim N(\mu,\sigma^2I)$, form an orthonormal basis $U_i$ of each image. Then $U_i^\top v$ are jointly Gaussian with zero cross-block covariance. They are independent, and $\|P_iv\|^2/\sigma^2$ is chi-square with $d_i$ degrees of freedom and noncentrality $\|P_i\mu\|^2/\sigma^2$. The centered case gives the standard central chi-square decomposition.

For a fixed-design nested regression, obtain projectors $P_0$ and $P_1$ from orthonormal bases of the reduced and full design column spaces. Set $P_{\Delta}=P_1-P_0$ and $P_e=I-P_1$. The ranks sum to $n$, and under the reduced-model null the mean lies in $\operatorname{im}(P_0)$. Under spherical Gaussian errors, the residual sums of squares drop and full-model residual sum of squares, $v^\top P_\Delta v$ and $v^\top P_ev$, are independent central chi-square variables times $\sigma^2$. Dividing by their respective ranks before taking the ratio gives the exact $F_{d_1-d_0,n-d_1}$ statistic, where $d_0,d_1$ here are the reduced and full design ranks. This is an application of the theorem. The article itself contains no simulation or estimated parameters.

In numerical work, determine ranks from a common tolerance in QR or SVD and test nestedness by projecting the reduced basis into the full span. With nonspherical Gaussian errors of known positive definite covariance, apply the argument to whitened data and the corresponding whitened design. For estimated covariance, heteroskedasticity or serial dependence, a Euclidean orthogonal decomposition of the observed returns is insufficient for the exact central $F$ law. Likewise, selecting the additional factors using the same returns changes the reference distribution. Those issues enter at the probability step. The geometric identity itself involves no data-generating law.
