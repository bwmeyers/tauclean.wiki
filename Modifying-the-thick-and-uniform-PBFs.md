[Williamson (1972)](https://ui.adsabs.harvard.edu/abs/1972MNRAS.157...55W/abstract) derived the thick screen and uniform media pulse broadening functions from ray optics principles. In some cases, the elongated tails of these distributions are difficult to reconcile with data. Instead, Williamson also suggested that it would be possible to have rise-times of the scattered pulse be defined by these functions, but the decay defined as the usually expected "thin screen", after an appropriate delay (p68, after Fig. 9). Specifically, the time at which the one-sided exponential decay kicks in (after the PBF peak) is:
* ![thickdel](https://latex.codecogs.com/svg.latex?%5CDelta_%7B%5Crm%20pbf%7D%3D%5Ctau%5Cln%284/%5Cpi%29%5Capprox%200.24%5Ctau) for the thick screen model, and
* ![uniformdel](https://latex.codecogs.com/svg.latex?%5CDelta_%7B%5Crm%20pbf%7D%3D%5Ctau%5Cln%202%5Capprox%200.69%5Ctau) for the uniform medium model

Initially, a first approximation to implementing this is to just cut the thick/uniform PBF at the appropriate time and then append a scaled thin screen with the same scattering time scale such that at large times the PBF decays to zero. This will introduce discontinuities in the PBFs, which is not desirable. Instead, in `tauclean`, we make use of a "joining" function, that smoothly transitions between the two regimes.

In this case, we model the modified PBFs as:

![combinedpbfs](https://latex.codecogs.com/svg.latex?g%28t%3B%5Ctau%29%3D%5Ctextrm%7BPBF%7D_1%28t%3B%5Ctau%29%20&plus;%20%5Cfrac%7B1&plus;%5Ctanh%5Cleft%28k%28t-t_%7Bd%7D%29%5Cright%29%7D%7B2%7D%5Cleft%5B%5Ctextrm%7BPBF%7D_2%28t%3B%5Ctau%29-%5Ctextrm%7BPBF%7D_1%28t%3B%5Ctau%29%5Cright%5D)

where ![transtime](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7B%5Crm%20d%7D%20%3D%20%5CDelta_%7B%5Crm%20pbf%7D%20&plus;%20t_%7B%5Crm%20peak%7D) and ![peaktime](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7B%5Crm%20peak%7D) is the peak time of the relevant PBF (which can be derived analytically). In this case, ![pbf1](https://latex.codecogs.com/svg.latex?%7B%5Crm%20PBF%7D_1) is either the thick or uniform screen, and ![pbf2](https://latex.codecogs.com/svg.latex?%7B%5Crm%20PBF%7D_2) is a thin screen (one-sided exponential) with the same scattering time. The factor, ![equation](https://latex.codecogs.com/svg.latex?%5Cinline%20k), defines how smoothly the functions join -- smaller values make a smoother transition, larger values drive the ![tanh](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Ctanh%28x%29) component of the function towards a step (i.e. Heaviside step function) and thus make the transition more abrupt. This particular functional form was chosen based on [this](https://math.stackexchange.com/a/45335) StackExchange post, specifically because it is infinitely smooth.

Generally, the amount you will want to smooth depends on the value of ![tau](https://latex.codecogs.com/svg.latex?%5Cinline%20%5Ctau), thus we scale the smoothing factor as:

![smoothfact](https://latex.codecogs.com/svg.latex?k%28%5Ctau%29%20%3D%200.09%5Cleft%28%5Cfrac%7B30%7D%7B%5Ctau%7D%5Cright%20%29)

which is somewhat arbitrary, but has empirically worked in our tests. Now, the modified PBF has the rise-time defined in the original PBF with a tail described by a thin screen exponential decay, and is normalised to have unit area so the fluence is conserved.

