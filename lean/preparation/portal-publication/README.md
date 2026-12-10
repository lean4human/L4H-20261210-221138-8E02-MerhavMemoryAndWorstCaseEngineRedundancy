# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can memory reduce worst-case redundancy in finite-state information engines?

## Original statement

    Fix a finite alphabet $\mathcal X$ with at least two symbols and positive integers $p,q$. Put $m=qp$ and $A=|\mathcal X|^p$. For a deterministic word $x^N\in\mathcal X^N$ of positive length divisible by $m$, let $\widehat H_p(x^N)$ be the entropy of the empirical distribution of its consecutive, nonoverlapping $p$-blocks, starting at the first symbol. For a fixed engine $E$ let $\langle W_N(x^N)\rangle_E$ be the mean total extracted work over its thermal randomness. The dimensionless shortfall per symbol is
    $$
    \Delta_{E,N}(x^N)=\ln|\mathcal X|-\frac{\widehat H_p(x^N)}p-\frac{\langle W_N(x^N)\rangle_E}{NkT}.
    $$
    For a single segment $b\in\mathcal X^m$, write $t(b)$ for the empirical distribution of its $q$ aligned $p$-blocks. The memoryless benchmark in Theorem 5 is
    $$
    R_{p,q}=\frac{\ln S_q(A)}m,\qquad
    S_q(A)=\sum_{b\in\mathcal X^m}\exp\{-qH(t(b))\}.
    $$
    Can a single autonomous engine $E\in\mathcal E(m,s)$ for some positive integer $s$, chosen in advance, beat this benchmark by a positive margin $\varepsilon$ uniformly over all positive aligned lengths and all inputs? In symbols, is there such an $E$ and $\varepsilon>0$ with
    $$
    \Delta_{E,N}(x^N)\le R_{p,q}-\varepsilon
    \qquad\text{for every }N\in m\mathbb N_{>0}\text{ and }x^N\in\mathcal X^N?
    $$
    Merhav suggests a sequential universal code across segments as a possible route, aiming for worst-case total regret $N\Delta_{E,N}(x^N)$ at most logarithmic in $N$. In the fixed finite-time model, the strict work-rate bound in the Trureturing formalization forces at least linear growth of this regret on constant tapes for each fixed engine.

## Source or original work

    Neri Merhav, Universal Work Extraction from Individual Sequences by Finite–State Information Engines, arXiv:2611.33984v1, 25 November 2026. See Section 7.3, the paragraph immediately following equation (7.12), and the first question under “Open problems” in Section 9, on printed pages 20 and 23.

## Definitions and assumptions

    All logarithms are natural. For a probability distribution $P$, $H(P)=-\sum_a P(a)\ln P(a)$ with $0\ln 0=0$. The temperature and Boltzmann constant satisfy $kT>0$.
    
    In the autonomous model, an engine in $\mathcal E(m,s)$ is a finite cascade of $L\ge1$ stages, all using the same aligned segments of length $m$. Stage $r$ has a nonempty finite memory $S_r$ and $\prod_{r=1}^L |S_r|\le s$. Its Markov state $z\in\mathcal X^m\times S_r$ consists of the current segment and the active memory. The stage has fixed finite energies $E_r(z)$ and a fixed continuous-time generator $Q_r$ with nonnegative off-diagonal rates and zero row sums. Put $e_r(z)=E_r(z)/(kT)$. Detailed balance and the interaction kernel are
    $$
    e^{-e_r(z)}Q_r(z,z')=e^{-e_r(z')}Q_r(z',z),
    \qquad P_r=\exp(\tau_r Q_r),
    $$
    with a fixed finite interaction time $\tau_r\ge0$. Stage $r$ passes its outgoing segment to the next stage and retains its own updated memory for the next segment. Other memories stay fixed during the interaction. The total work sums the energy changes $E_r(z')-E_r(z)$ for all interactions. Segment replacement contributes zero work. The joint initial memory law, the number of stages, the memory budget, the energies, the rates and the interaction times are fixed before both the input and its length.
