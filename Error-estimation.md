One of the most difficult aspects of the scattering deconvolution process is getting a reasonable estimate of the uncertainties. 

## Currently implemented
To first order, the positivity (f_r) figure of merit that is calculated for each trial deconvolution is akin to a Chi-squared statistic. Thus, one approach is to use the "best fit" f_r and search for the scattering time scale corresponding to f_r + 1. This is achieved by fitting a linear slope to the f_r distribution after the nominal best-fit f_r. The difference between the best-fit scattering time and that corresponding to the best-fit f_r + 1 is taken as the measurement error. Generally speaking, this produces uncertainties on the order of a few percent. 

## Musings and other possible ideas
An additional (admittedly conservative) uncertainty to add to the above is the time bin width, since it is technically not feasible to resolve features at time scales less than this. 