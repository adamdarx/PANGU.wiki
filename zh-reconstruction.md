[English](reconstruction) | **中文**

# Reconstruction 与限制器

有限体积方法保存 cell average $q_i$，而 Riemann solver 需要面 $i+1/2$ 两侧状态 $q^L_{i+1/2}$、$q^R_{i+1/2}$。PANGU 通过静态注册表选择 DC、PLM、PPM、PPMC 或 WENO-Z。

## DC

$$
q^L_{i+1/2}=q_i,\qquad q^R_{i+1/2}=q_{i+1}.
$$

DC 空间一阶、最耗散，只读取面相邻两个 cell。

## PLM 与 MC 限制器

令 $\Delta_-=q_i-q_{i-1}$、$\Delta_+=q_{i+1}-q_i$。当前实现的 MC increment 为

$$
\delta_i=
\begin{cases}
\dfrac{\Delta_-\Delta_+}{\Delta_-+\Delta_+}, & \Delta_-\Delta_+>0,\\
0, & \Delta_-\Delta_+\le0.
\end{cases}
$$

代码中的 increment 是传统 MC slope 的一半，因此 $q_{i,L}=q_i-\delta_i$、$q_{i,R}=q_i+\delta_i$。PLM 至少需要 2 个 ghost cell。

## PPM

PPM 先构造四阶候选共享面值

$$
q_{i+1/2}^{(4)}=\frac{7}{12}(q_i+q_{i+1})-\frac{1}{12}(q_{i-1}+q_{i+2}),
$$

再截断到相邻 cell 值之间。若 $(q_R-q_i)(q_i-q_L)\le0$，parabola 降为常数；否则限制过大的曲率。PPM 使用半径 3 stencil，至少需要 3 个 ghost cell。

## PPMC

PPMC 的未限制面值为

$$
q_{i+1/2}=\frac{q_i+q_{i+1}}{2}+\frac{\delta_i-\delta_{i+1}}{6}.
$$

随后比较相邻二阶差分的符号和大小，限制面曲率，并在非单调 cell 中选择光滑极值修正或 $2:1$ edge difference 限制。PPMC 与 PPM 不是别名。

## WENO-Z

WENO-Z 使用三个候选多项式与光滑指标 $\beta_k$：

$$
\tau_5=|\beta_0-\beta_2|,\qquad
\alpha_k=d_k\left[1+\left(\frac{\tau_5}{\beta_k+\epsilon}\right)^2\right],
$$

其中 $(d_0,d_1,d_2)=(0.1,0.6,0.3)$、$\epsilon=10^{-42}$，归一化 $\omega_k=\alpha_k/\sum_j\alpha_j$ 后组合候选值。

## 方法表

| 输入值 | 方法 | 最小 ghost | 典型用途 |
|---|---|---:|---|
| `dc` | DC | 2 | 调试、FOFC fallback |
| `plm` | PLM+MC | 2 | 通用稳健起点 |
| `ppm`, `ppm4` | PPM | 3 | 平滑结构、高分辨率 |
| `ppmc` | PPMC | 3 | 光滑极值保护 |
| `wenoz` | WENO-Z | 3 | 高阶平滑波 |

输入值按接口要求使用小写；正文算法名使用全大写。比较方法时固定 EOS、Riemann solver、CFL、时间积分器和网格。
