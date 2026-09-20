**English** | [中文](zh-riemann-solvers)

# Riemann solvers

Let $(U_L,F_L)$ and $(U_R,F_R)$ be the conserved states and fluxes on both sides of a face. Each solver is a compile-time type inside the Kokkos kernel; unsupported EOS–solver combinations are rejected during initialization.

## LLF

With $a=\max(|v_{n,L}|+c_L,|v_{n,R}|+c_R)$, using the fast magnetosonic speed for MHD,

$$
F_{\rm LLF}=\frac{F_L+F_R}{2}-\frac{a}{2}(U_R-U_L).
$$

LLF is robust and dissipative and is the FOFC fallback.

## HLLE

For bounding speeds $S_L<0<S_R$,

$$
F_{\rm HLLE}=\frac{S_R F_L-S_L F_R+S_LS_R(U_R-U_L)}{S_R-S_L},
$$

with

$$
S_L=\min(\tilde v_n-\tilde c,v_{n,L}-c_L),\qquad
S_R=\max(\tilde v_n+\tilde c,v_{n,R}+c_R).
$$

HLLE does not explicitly recover the contact wave but is generally less dissipative than LLF.

## HLLC

HLLC adds a contact speed between the bounding waves:

$$
S_M=\frac{p_L+\rho_L(v_{n,L}-S_L)v_{n,L}-p_R-\rho_R(v_{n,R}-S_R)v_{n,R}}
{\rho_L(v_{n,L}-S_L)-\rho_R(v_{n,R}-S_R)}.
$$

The flux is selected from the left, left-star, right-star, or right state according to where zero lies relative to $S_L,S_M,S_R$. HLLC requires an energy equation and is rejected for isothermal Hydro.

## Roe

$$
F_{\rm Roe}=\frac{F_L+F_R}{2}-\frac12\sum_p|\tilde\lambda_p|\alpha_p\tilde r_p.
$$

Roe resolves characteristic waves with low dissipation but is sensitive to invalid averaged states; the implementation detects dangerous candidates and falls back to LLF.

## MHD fast magnetosonic speed

With sound speed squared $a^2$, $v_A^2=B^2/\rho$, and $v_{A,n}^2=B_n^2/\rho$,

$$
c_f^2=\frac12\left[(a^2+v_A^2)+
\sqrt{(a^2+v_A^2)^2-4a^2v_{A,n}^2}\right].
$$

## HLLD

HLLD recovers a contact wave and two Alfvén waves:

$$
S_L<S_L^*<S_M<S_R^*<S_R,\qquad
S_{L,R}^*=S_M\mp\frac{|B_n|}{\sqrt{\rho_{L,R}^*}}.
$$

It first determines common total pressure and $S_M$, then constructs star and double-star states. HLLD preserves Alfvén and contact structure more sharply but is more sensitive in low-pressure, strongly magnetized states.

| System | Solvers |
|---|---|
| Ideal Hydro | LLF, HLLE, HLLC, Roe |
| Isothermal Hydro | LLF, HLLE, Roe |
| Ideal/isothermal MHD | LLF, HLLE, HLLD |
| Relativistic Hydro/MHD | LLF and HLLE implementations in the relativistic registry |

Input values remain lowercase, for example `rsolver = hllc`; algorithm names in prose remain uppercase.
