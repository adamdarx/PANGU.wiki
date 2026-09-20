[English](select-a-riemann-solver) | **中文**

# 如何选择 Riemann 求解器

## 修改

```

ini
<hydro>
rsolver = hlle
```

或：

```

ini
<mhd>
rsolver = hlld
```

Hydro 支持 `llf`、`hlle`、`hllc`、`roe`；MHD 支持 `llf`、`hlle`、`hlld`。

## 先检查组合

```

sh
build-serial/src/pangu --check-input -i case.in hydro/rsolver=hllc
```

isothermal Hydro 不支持 HLLC，会明确失败。MHD 不接受 Hydro 的 HLLC/Roe。

## 推荐比较顺序

1. 用 LLF 建立最稳健基线；
2. 用 HLLE 检查外侧波；
3. Hydro 接触重要时测试 HLLC/Roe；MHD 测 HLLD；
4. 固定其他算法，比较场、守恒、FOFC 和运行时间；
5. 在至少两个分辨率上确认结论。

若低耗散求解器失败而 LLF 成功，先检查初值、CFL、floor、重构和边界，不要把 LLF 结果自动视为正确参考。

概念解释见[Riemann 求解器](zh-riemann-solvers)。
