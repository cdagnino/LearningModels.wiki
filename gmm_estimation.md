+ Z: store or product characteristics
+ $\beta$: vector of possible demand elasticities (one for each subjective "model")
+ $\lambda$: vector of subjective weights on "demand models".
+ $\theta = [\theta^H, \theta^{E[\beta ]}]$:  deep parameters. These are the ones estimated through the GMM procedure
+ $H(\lambda) = g_h (\theta^H, z) $. Entropy equation
+ $E(\beta(\lambda)) = g_{\beta} (\theta^{E[\beta ]}, z) $. Mean $\beta$ equation



Z ---> [\theta^H, \theta^{E[\beta ]}] ---> H(\lambda), E(\beta(\lambda)) ---> \lambda^0 (lambda at time 0)

After $\lambda^0$, the entire $\{q^*_t, price^*_t\}_{t=0}^T$ can be generated.

$q^*_t, price^*_t$ is then compared to the observed $q^o_t, price^o_t$ and a GMM error is calculated.

The deep parameters $\theta$ are chosen to minimize this difference.