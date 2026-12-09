# particle-filter

A bootstrap particle filter and an extended Kalman filter, from scratch in
NumPy, compared on the Kitagawa nonlinear model. Three resampling schemes
(multinomial, systematic, residual) and ESS tracking at every step.

On the Kitagawa model (100 steps, 20 seeds) the filter reaches 3.06 RMSE
against 10.31 for the EKF, whose linearization of the squared observation
keeps it chasing the wrong mode. Two honest findings from the sweeps:
particle count barely matters once the cloud loses a mode (RMSE flat from
200 to 5000 particles), and the resampling schemes sit within noise of each
other on RMSE.

Code: https://github.com/midya8/particle-filter
