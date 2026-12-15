# Coupler Atlas

[Open the interactive preview](https://chengadi.science/coupler-atlas/)

Which controlled-Z pulse would you choose if the coupler frequency drifted after calibration? I compared a 32 ns pulse with a 96 ns pulse. In this simulation, the answer depends on whether you can recalibrate the local phases as the frequency changes.

## Try it locally

Download and extract the repository, then open [index.html](index.html) in a browser with JavaScript enabled. Keep the two images alongside it. The demo works offline without a build step.

1. Start with **Fixed phases**. Move the slider to see why the pulse with the smaller error at zero offset can have a larger error across the sweep.
2. Select **Recalibrate**. The ranking reverses if you know the offset and adjust the phases each time.
3. Select **Add noise** to keep the original phases and include illustrative relaxation and dephasing.

| Mean simulated gate infidelity | 32 ns | 96 ns |
| --- | ---: | ---: |
| Fixed phases | 0.230% | 0.405% |
| Recalibrated at each offset | 0.158% | 0.154% |
| Fixed phases with noise | 0.368% | 0.754% |

Each mean covers 120 equally spaced offsets inside ±3 MHz, excluding the three design points. These curves were computed in advance. The preview contains the interactive display and its published values. The simulation and pulse optimization code remain private.

## One more measurement

A separate panel uses published residual ZZ measurements from four qubit pairs on a single Delft chip. Compare the fit before and after adding one measured point. A sensitivity rule chose the same point as the simple farthest-frequency rule for all four pairs. Try **C04** to see how much error remains. These data cannot establish either pulse's gate fidelity.

[Gate physics](https://doi.org/10.1103/PhysRevX.11.021058) · [Vallés-Sanclemente et al.](https://arxiv.org/abs/2503.13225) · [Source data from DiCarloLab Delft](https://github.com/DiCarloLab-Delft/SpectatorEffectsTunableCouplers)

[Chen Gadi](https://chengadi.science/) · [Original public preview](https://github.com/chen-Quantum/chen-quantum.github.io/tree/0fc849868d50444264018bcb700a75e5f470da6e/public/coupler-atlas)
