# Mathematical Model
## Overview
In the past, spectroscopic fitting has been possible with intensity estimates, or area
integration. However, in-vivo where spectral resolution and signal to noise is limited,
mathematical modeling is essential.

The model used depends on the characteristics of the data, as well as the post-processing
steps that transform the data.

FitMAN incorporates two basic model functions. One describes spectroscopic data in the
measurement (time) domain, while the other describes spectroscopic data in the
frequency domain (after Fast Fourier Transform). Real and imaginary data must both be
present for fitting. The fitting routine uses a Levenberg-Marquart minimization routine.

The time domain model function used by the fitMAN minimization routine is given by the following equation:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\hat{y}(n)=\sum_{k=1}^{K}&space;c_k&space;~&space;e^{j(2\pi\omega_k(n\Delta&space;t&plus;t_0)&plus;\phi_k)}&space;~&space;e^{-\pi&space;\alpha_k&space;\left|n&space;\Delta&space;t&space;&plus;&space;t_0\right|}&space;~&space;e^{-(\pi^2/(4&space;\log&space;2))&space;\beta_k^2&space;(n\Delta&space;t&plus;t_0)^2}" title="\hat{y}(n)=\sum_{k=1}^{K} c_k ~ e^{j(2\pi\omega_k(n\Delta t+t_0)+\phi_k)} ~ e^{-\pi \alpha_k \left|n \Delta t + t_0\right|} ~ e^{-(\pi^2/(4 \log 2)) \beta_k^2 (n\Delta t+t_0)^2}" />
</p>

where

* <img src="https://latex.codecogs.com/svg.latex?\hat{y}(n)" /> = Sampled points along the estimated time domain signal at points _n_ where _n_ = 1, 2, ... , _N_
* _k_ = Resonance index, where _k_ = 1, 2, ... , _K_
* _K_ = Maximum number of resonances
* _N_ = Maximum number of discrete samples
* <img src="https://latex.codecogs.com/svg.latex?\omega_k" /> = Chemical shift (frequency) of resonance _k_
* <img src="https://latex.codecogs.com/svg.latex?c_k" /> = Amplitude of resonance _k_
* <img src="https://latex.codecogs.com/svg.latex?\alpha_k" /> = Lorentzian damping of resonance _k_
* <img src="https://latex.codecogs.com/svg.latex?\beta_k" /> = Gaussian damping of resonance _k_
* <img src="https://latex.codecogs.com/svg.latex?\phi_k" /> = Phase of resonance _k_
* <img src="https://latex.codecogs.com/svg.latex?t_0" /> = Delay time (time between center of stimulated echo and first readout point)
* <img src="https://latex.codecogs.com/svg.latex?\Delta_t" /> = Dwell time

The frequency domain model function used by the fitMAN minimization routine is given by the following equation:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\hat{F}(s)=\sum_{k=1}^K&space;\frac{c_k}{2\pi(j(\omega_k&space;-&space;s)-\alpha_k)}&space;~&space;e^{j(2\pi\omega_k&space;t_0&space;&plus;&space;\nu_k)-2\pi\alpha_k&space;t_0}" title="\hat{F}(s)=\sum_{k=1}^K \frac{c_k}{2\pi(j(\omega_k - s)-\alpha_k)} ~ e^{j(2\pi\omega_k t_0 + \nu_k)-2\pi\alpha_k t_0}" />
</p>

where

* <img src="https://latex.codecogs.com/svg.latex?\hat{F}(s)" /> = sampled points along spectrum at frequency _s_
* <img src="https://latex.codecogs.com/svg.latex?t_0" /> = delay time
* <img src="https://latex.codecogs.com/svg.latex?c_k" />, <img src="https://latex.codecogs.com/svg.latex?\alpha_k" />, <img src="https://latex.codecogs.com/svg.latex?\omega_k" />, <img src="https://latex.codecogs.com/svg.latex?\phi_k" /> = real valued amplitude, Lorentzian damping factor, angular frequency, and phase of sinusoid number _k_

Both time and frequency domain model functions incorporate phase and delay time as
parameters to be fit. The Frequency domain model function does not include a term for
Gaussian damping.