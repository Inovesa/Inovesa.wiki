## Program Information
###  -h [ --help ]
print help message

###  --copyright
print copyright information

###  --version
print version string

## General Program Parameters
###  --cldev arg (=0)
OpenCL device to use ('-1' lists available devices)

###  -c [ --config ] arg
name of a file containing a configuration.

###  --ForceOpenGLVersion arg (=2)
Force OpenGL version

###  -g [ --gui ] arg (=1)
Show phase space view

###  -o [ --output ] arg
name of file to safe results.

###  --SavePhaseSpace arg (=0)
save every outstep's phase space to HDF5 file

###  --SaveSourceMap arg (=0)
save every outstep's source map to HDF5 file

###  --tracking arg
file containing starting positions (grid points)of particles to be (pseudo-) tracked

###  -v [ --verbose ] arg (=0)
print information more detailed

## Non-Physical (Numerical) Parameters for Simulation:
###  -N [ --steps ] arg (=1000)
Steps for one synchrotron period

###  -n [ --outstep ] arg (=100)
Save results every n steps.

###  -p [ --padding ] arg (=8)
Factor for zero padding of bunch profile when doing DFT.

###  --RoundPadding arg (=1)
Always do zero padding up to 2^n

###  -P [ --PhaseSpaceSize ] arg (=12)
Size of phase space (in q/p coordinates)

###  --PhaseSpaceShiftX arg (=0)
Shift grid by X mesh points. For example

    $ inovesa --GridSize 4 --PhaseSpaceSize 3 --PhaseSpaceShiftX 0

will result in four grid points at -1.5, -0.5, 0.5, and 1.5. Using

    $ ./inovesa --GridSize 4 --PhaseSpaceSize 3 --PhaseSpaceShiftX 1

the grid points will be at -2.5, -1.5, -0.5, and 0.5. To explicitly include 0, a possibility would be

    $ ./inovesa --GridSize 4 --PhaseSpaceSize 3 --PhaseSpaceShiftX -0.5

which results in four grid points at -1.0, 0.0, 1.0, and 2.0.


###  --PhaseSpaceShiftY arg (=0)
Shift grid by Y mesh points

###  --RenormalizeCharge arg (=0)
* \>0: renormalize charge every n-th simulation step
* =0: do just one initial renormalization
* <0: no renormalization

###  --RotationType arg (=2)
Used implementation for rotation
* 0: Standard rotation without source map
* 1: Standard rotation with source map
* 2: Manhattan rotation
###  -s [ --GridSize ] arg (=256)
Number of mesh points per dimension

###  -T [ --rotations ] arg (=5)
Simulated time (in number of synchrotron periods)

###  --derivation arg (=4)
Number of grid points to be used to numerically find derivative

###  --InterpolationPoints arg (=4)
Number of grid points to be used for interpolation

###  --InterpolateClamped arg (=0)
Restrict result of interpolation to the values of the neighboring grid points

## Physical Parameters for Simulation:
###  --alpha0 arg (=4e-3)
Linear Momentum compaction factor (1)

###  --alpha1 arg (=0)
Quadratic Momentum compaction factor (1)

###  --alpha2 arg (=0)
Cubic Momentum compaction factor (1)

###  -f [ --SyncFreq ] arg (=(ignore))
Synchrotron frequency (Hz), will overwrite alpha0

###  -F [ --RevolutionFrequency ] arg (=9e6)
Revolution frequency (Hz)

###  -d [ --DampingTime ] arg (=0.001)
Damping time (s)

###  -H [ --HarmonicNumber ] arg (=50)
Harmonic Number (1)

###  -i [ --InitialDistFile ] arg
might be:
* Inovesa result file (.hdf5, .h5)
* grayscale png (.png) file
* text file (.txt) w/ particle coordinates
* '/dev/null' to explicitly state no read-in

###  --InitialDistStep arg (=-1)
Select step of HDF5 file for initial distribution (negative values count from the back)

###  --InitialDistZoom arg (=1)
Magnification for generation of initial distribution

###  -I [ --BunchCurrent ] arg (=3e-3)
Ring current due to a single bunch (A)

###  -R [ --BendingRadius ] arg (=-1)
* \>0: Bending radius of accelerator (m)
* <0: calculate from RevolutionFrequency

###  -E [ --BeamEnergy ] arg (=1.3e9)
Beam energy (eV)

###  -e [ --BeamEnergySpread ] arg (=4.7e-4)
Natural energy spread (relative)

###  -Z [ --Impedance ] arg
File containing impedance information. (Feature in development.)

###  -G [ --VacuumGap ] arg (=0.03)
Full height of vacuum chamber (m)
* <0: free space CSR
* =0: no CSR
* \>0: parallel plates CSR with a gap of G
(|G| also used as size of the beam pipe for other impedances)

###  --UseCSR arg (=1)
Switch to turn off CSR in beam-dynamics computations for VacuumGap != 0

###  --CollimatorRadius arg (=0)
Radius of collimator opening (m)
* <=0: no collimator

###  --WallConductivity arg (=0)
Conductivity of the vacuum pipe (S/m)
* <=0: perfect conductor

###  --WallSusceptibility arg (=0)
Magnetic susceptibility of the vacuum pipe (1)
* Values smaller -1 will default to -1

###  --CutoffFreq arg (=23e9)
Beamline cutoff frequency (Hz)

###  -V [ --AcceleratingVoltage ] arg (=1e6)
Accelerating Voltage (V) for one revolution

###  -w [ --WakeFunction ] arg
File containing wake function. (Feature [in development](https://github.com/Inovesa/Inovesa/issues/2).)