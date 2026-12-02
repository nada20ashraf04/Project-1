# CE3 Project 1 - Fading channel emulator and AI channel modelling

Team 03 - Sarah Hesham, Nada Ashraf, Abdelaziz Hassan

## How to run
1. Put all .m files in one folder and make it the MATLAB current folder.
2. Run the four scripts in this order (each one clears the workspace and uses a fixed seed):
   ```matlab
   partA_validate   % Figs. 2-3  (seed rng(1))
   partA_tdl        % Fig. 4     (seed rng(2))
   partB_final      % Fig. 5, Table II  (seed rng(2026))
   partC_ml         % Fig. 6, Table III (seed rng(2026))
   ```
3. Figures are written to `figs/`, tables are printed in the Command Window.

## Files
| File | Purpose | Report item |
|---|---|---|
| doppler_freq.m | maximum Doppler shift | - |
| jakes_rayleigh.m | Clarke/Jakes sum of sinusoids (N >= 32) | Part A |
| rician_channel.m | Rician fading, K in dB (-Inf = Rayleigh) | Part A |
| partA_validate.m | pdf, autocorrelation, LCR/AFD | Figs. 2-3 |
| partA_tdl.m | TDL channel, delay spread, coherence bandwidth, H(f,t) | Fig. 4 |
| partB_final.m | BPSK/QPSK BER, MRC, penalty table | Fig. 5, Table II |
| partC_ml.m | C1: LOS detection and K estimation (boosted trees vs moments) | Fig. 6, Table III |

Requirements: MATLAB R2016b or newer (local functions in scripts);
Statistics and Machine Learning Toolbox for partC_ml.m.
Tested on MATLAB Online R2026b (update 2).
