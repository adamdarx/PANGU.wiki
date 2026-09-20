[English](riemann-solvers) | **中文**

# Riemann Solver

设面左右守恒状态与通量为 $(U_L,F_L)$、$(U_R,F_R)$。具体 solver 作为编译期类型进入 Kokkos kernel；非法 EOS–solver 组合在初始化时拒绝。

## LLF

令 $a=\max(|v_{n,L}|+c_L,|v_{n,R}|+c_R)$，其中 MHD 用快速磁声速代替声速，则

$$
F_{\rm LLF}=\frac{F_L+F_R}{2}-\frac{a}{2}(U_R-U_L).
$$

LLF 最稳健、最耗散，也是 FOFC 的低阶 fallback。

## HLLE

以 $S_L<0<S_R$ 包络完整波系：

$$
F_{\rm HLLE}=\frac{S_R F_L-S_L F_R+S_LS_R(U_R-U_L)}{S_R-S_L}.
$$

PANGU 同时使用 Roe-averaged 和 one-sided speed：

$$
S_L=\min(\tilde v_n-\tilde c,v_{n,L}-c_L),\qquad
S_R=\max(\tilde v_n+\tilde c,v_{n,R}+c_R).
$$

HLLE 不显式恢复内部接触波，但通常比 LLF 少一些耗散。

## HLLC

HLLC 在外侧波之间增加接触速度

$$
S_M=\frac{p_L+\rho_L(v_{n,L}-S_L)v_{n,L}-p_R-\rho_R(v_{n,R}-S_R)v_{n,R}}
{\rho_L(v_{n,L}-S_L)-\rho_R(v_{n,R}-S_R)}.
$$

根据零速度位于 $S_L,S_M,S_R$ 的哪个区间选择左、左 star、右 star 或右通量。HLLC 需要能量方程，因此 isothermal Hydro 明确拒绝 HLLC。

## Roe

$$
F_{\rm Roe}=\frac{F_L+F_R}{2}-\frac12\sum_p|\tilde\lambda_p|\alpha_p\tilde r_p.
$$

Roe solver 低耗散地分辨特征波，但对异常平均态更敏感；实现检测危险候选并回退到 LLF。

## MHD 快速磁声速

令 $a^2$ 为声速平方、$v_A^2=B^2/\rho$、$v_{A,n}^2=B_n^2/\rho$：

$$
c_f^2=\frac12\left[(a^2+v_A^2)+
\sqrt{(a^2+v_A^2)^2-4a^2v_{A,n}^2}\right].
$$

MHD LLF/HLLE 用 $|v_n|+c_f$ 或相应外侧界，并同时产生 CT 使用的 transverse magnetic flux。

## HLLD

HLLD 恢复接触波和两条 Alfvén 波：

$$
S_L<S_L^*<S_M<S_R^*<S_R,\qquad
S_{L,R}^*=S_M\mp\frac{|B_n|}{\sqrt{\rho_{L,R}^*}}.
$$

它先求共同总压与 $S_M$，再构造左右 star 和 double-star state。HLLD 通常更清晰地保留 Alfvén 与接触结构，但对低压和强磁化状态更敏感。

## 可用组合

| 系统 | Solver |
|---|---|
| ideal Hydro | LLF、HLLE、HLLC、Roe |
| isothermal Hydro | LLF、HLLE、Roe |
| ideal/isothermal MHD | LLF、HLLE、HLLD |
| relativistic Hydro/MHD | 相对论注册表中的 LLF/HLLE 类实现 |

输入值使用小写，例如 `rsolver = hllc`；正文中的算法名称保持全大写。
