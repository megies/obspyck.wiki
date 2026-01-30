## Description
ObsPyck is a GUI application that is intended to
cover the tasks in a standard analysis workflow for seismic events
in seismological observatory practice. To achieve this
ObsPyck heavily relies on several ObsPy modules.

#### Data Retrieval
ObsPyck can connect to different servers
(FDSNWS, ArcLink, Seedlink, SeisHub, local SDS directory tree),
automatically fetches waveforms and metadata
(instrument responses, station coordinates) for given time span and
network/station IDs and shows all fetched data in a fully
interactive screen. Waveform data can also be visualized in
form of spectrograms. There is also support for local files
(all file formats recognized by ObsPy, metadata has to be supplied
in either StationXML or Dataless SEED/XSEED).

#### Data Analysis
ObsPyck can then be used to set P and S
wave picks (or custom defined phases) as well as set amplitude
maxima/minima for magnitude
estimation. These pick data can then be used to run various
external programs (e.g.
[Hypo Inverse 2000](http://earthquake.usgs.gov/research/software/#HYPOINVERSE),
[NLLoc](http://alomax.free.fr/nlloc/),
[FocMec](http://www.iris.edu/software/downloads/processing/)) that are addressed via system calls.
Local magnitudes are
calculated using ObsPy (including instrument corrections with
fetched response information). The resulting event location and
additional information is displayed together with station
magnitudes and locations and in an interactive map.

#### Upload/Storage of Results
Finally the event results can be saved locally to a [QuakeML](https://quake.ethz.ch/quakeml) file and also uploaded if connected to a SeisHub or [Jane](https://github.com/krischer/jane/) server.

## Installation

**ObsPyck has been ported to Python 3 and Qt 5 with version 0.8.0. Main functionality has been tested but some less frequently used code in subroutines might still fail after the port. Please open an issue on GitHub if you run into problems.**

Recommended installation is via Anaconda. [Install Anaconda first, following their instructions](https://docs.anaconda.com/anaconda/install/) (only needed if you do not have an Anaconda installation already, of course). Then add the `conda-forge` channel and install obspyck. Using a dedicated environment specifically for obspy is strongly recommended:

```bash
$ conda config --add channels conda-forge
# pyproj only needed if nonlinloc coordinates have to be converted to lat/lon manually
# currently Python >=3.12 might not work see https://github.com/megies/obspyck/issues/109
$ conda create -n obspyck python=3.11 qt=5 'obspyck>=0.8' pyproj
Collecting package metadata (repodata.json): done
Solving environment: done

## Package Plan ##

  environment location: /home/megies/anaconda2/envs/obspyck-py3qt5

  added / updated specs:
    - flake8
    - obspyck[version='>=0.8']
    - pip
    - pyproj
    - python=3


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    matplotlib-3.3.3           |   py38h578d9bd_0           6 KB  conda-forge
    matplotlib-base-3.3.3      |   py38h5c7f4ab_0         6.7 MB  conda-forge
    obspyck-0.8.0              |     pyhd8ed1ab_0          82 KB  conda-forge
    ------------------------------------------------------------
                                           Total:         6.8 MB

The following NEW packages will be INSTALLED:

  _libgcc_mutex      conda-forge/linux-64::_libgcc_mutex-0.1-conda_forge
  _openmp_mutex      conda-forge/linux-64::_openmp_mutex-4.5-1_gnu
[...]
  matplotlib         conda-forge/linux-64::matplotlib-3.3.3-py38h578d9bd_0
  matplotlib-base    conda-forge/linux-64::matplotlib-base-3.3.3-py38h5c7f4ab_0
  mccabe             conda-forge/noarch::mccabe-0.6.1-py_1
  mysql-common       conda-forge/linux-64::mysql-common-8.0.21-2
  mysql-libs         conda-forge/linux-64::mysql-libs-8.0.21-hf3661c5_2
  ncurses            conda-forge/linux-64::ncurses-6.2-h58526e2_3
  nspr               conda-forge/linux-64::nspr-4.29-he1b5a44_1
  nss                conda-forge/linux-64::nss-3.58-h27285de_1
  numpy              conda-forge/linux-64::numpy-1.19.4-py38hf0fd68c_1
  obspy              conda-forge/linux-64::obspy-1.2.2-py38h8790de6_0
  obspyck            conda-forge/noarch::obspyck-0.8.0-pyhd8ed1ab_0
[...]
  pyproj             conda-forge/linux-64::pyproj-3.0.0.post1-py38h8df5ac0_0
  pyqt               conda-forge/linux-64::pyqt-5.12.3-py38ha8c2ead_4
  pysocks            conda-forge/linux-64::pysocks-1.7.1-py38h924ce5b_2
  python             conda-forge/linux-64::python-3.8.6-h852b56e_0_cpython
  python-dateutil    conda-forge/noarch::python-dateutil-2.8.1-py_0
  python_abi         conda-forge/linux-64::python_abi-3.8-1_cp38
  qt                 conda-forge/linux-64::qt-5.12.9-h1f2b2cb_0
[...]


Proceed ([y]/n)? 


Downloading and Extracting Packages
matplotlib-base-3.3. | 6.7 MB    | ##################################################################################################################################### | 100% 
matplotlib-3.3.3     | 6 KB      | ##################################################################################################################################### | 100% 
obspyck-0.8.0        | 82 KB     | ##################################################################################################################################### | 100% 
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
#     $ conda activate obspyck-py3qt5
#
# To deactivate an active environment, use
#
#     $ conda deactivate

(base) $ conda activate obspyck-py3qt5
(obspyck-py3qt5) $ obspyck -h

```

If the conda packages are outdated, it might work with current master from github. After the above installation of dependencies can do:

```bash
(obspyck) $ conda remove --force obspyck
(obspyck) $ pip install https://github.com/megies/obspyck/archive/refs/heads/master.zip
```

Alternatively, releases are also available on [pypi](https://pypi.python.org/pypi/obspyck) and can be installed using `pip`.

## Running obspyck

To run obspyck, simply activate that environment you created earlier and run `obspyck`:

```bash
$ conda activate obspyck
(obspyck) $ obspyck -h
Usage: 
 obspyck -t 2010-08-01T12:00:00 -d 30 [local waveform or station metadata files]

[...]
```

An example with US Transportable Array stations and the 2011 Oklahoma M 5.7 earthquake can be run like this (assuming a recent ObsPy installation which sets up the `~/.obspyckrc` file with the `EXAMPLE` station combination, see [here](https://github.com/megies/obspyck/blob/546938e472104ad9fda0e245504e56d62ac0e3ab/obspyck/example.cfg#L71) and [here](https://github.com/megies/obspyck/blob/546938e472104ad9fda0e245504e56d62ac0e3ab/obspyck/example.cfg#L114)):

``` bash
(obspyck) $ obspyck -s EXAMPLE -d 300 -o -10 -t 2011-11-06T03:53:10
```

More generally, command line options at time of writing are:

```bash
(obspyck) $ obspyck -t <starttime> [-config <config file>] [-s <station combinations>] [-d <time length of window>] [local waveform/station metadata files (e.g. StationXML)]
```

Notes:
* `obspyck -h` displays usage details
* Waveform files are a space-delimited set of filenames and paths. These files can be any Obspy-readable format – e.g. SAC, miniSEED, GCF. Can also be a single multiplexed miniSEED file.
* Station metadata can be specified as StationXML and/or Dataless SEED files containing metadata for stations to be analysed needs to be provided so station locations can be determined (and instrument response correction, if required). Only needed for local waveform files. When fetching data from servers / data centers, metadata are automatically fetched together with the waveforms.
* Time start in the typical obspy UTCDateTime object format: yyyy-mm-ddThh:mm:ss
* -d in seconds (optional). Default is defined in the config file.
* Config file: path and filename. Example is given in the Obspyck installation directory Obspyck/Obspyck/example.cfg. By default uses `~/.obspyckrc` which gets created from example config if not already present.


## Integrating with Hypoinverse (hypo2000)

* Need to make a directory for location of Obspyck plugins (e.g. Hypoinverse, Nonlinloc, Focmec) - directory name is defined in the .cfg file – ‘pluginpath’
* In the plug-in directory, you need the following: crustal velocity model (e.g. .crh); HypoInverse control file (e.g. .inp); hypoInverse binary executable file (see below)
* Binary executable: source code available from ftp://ehzftp.wr.usgs.gov/klein/hyp1.40/; pre-compiled Linux version from http://faldersons.net/Software/Hypoinverse/Hypoinverse.html; Linux binary should be named “hyp2000__Linux__64bit” for Linux 64-bit or “hyp2000__Darwin__64bit” for Mac OSX
* Hypoinverse working files are stored in temp directory determined by Python (normally /var/)

## Screenshots

### Warning: Unfortunately, screenshots might be outdated..

Clicking 'Overview' plots the Z trace of every stream.
[![https://raw.github.com/megies/misc/master/images/obspyck_overview.png](https://raw.github.com/megies/misc/master/images/obspyck_overview.png)](https://raw.github.com/megies/misc/master/images/obspyck_overview.png)

After zooming in using the mouse wheel (shift + mouse wheel to zoom amplitude) picks can be set using the mouse buttons (or at the mouse position with user-defined keys).
[![https://raw.github.com/megies/misc/master/images/obspyck_picking.png](https://raw.github.com/megies/misc/master/images/obspyck_picking.png)](https://raw.github.com/megies/misc/master/images/obspyck_picking.png)

After setting all picks the external location algorithm can be run e.g. by clicking 'do NLLoc'. The event location and information on residuals and magnitudes are displayed in an interactively zoomable map.
[![https://raw.github.com/megies/misc/master/images/obspyck_map.png](https://raw.github.com/megies/misc/master/images/obspyck_map.png)](https://raw.github.com/megies/misc/master/images/obspyck_map.png)

After locating, the synthetic picks from the residuals are shown in the stream view. This enables convenient refining of picks.
[![https://raw.github.com/megies/misc/master/images/obspyck_refine.png](https://raw.github.com/megies/misc/master/images/obspyck_refine.png)](https://raw.github.com/megies/misc/master/images/obspyck_refine.png)

Waveform data can also be visualized in form of spectrograms.
[![https://raw.github.com/megies/misc/master/images/obspyck_spectrogram.png](https://raw.github.com/megies/misc/master/images/obspyck_spectrogram.png)](https://raw.github.com/megies/misc/master/images/obspyck_spectrogram.png)

Focal mechanisms determined by FocMec can be visualized indicating alternative solutions.
[![https://raw.github.com/megies/misc/master/images/obspyck_focmec.png](https://raw.github.com/megies/misc/master/images/obspyck_focmec.jpg)](https://raw.github.com/megies/misc/master/images/obspyck_focmec.jpg)

A Wadati diagram can be plotted to estimate local Vp/Vs ratios.
[![https://raw.github.com/megies/misc/master/images/obspyck_wadati.png](https://raw.github.com/megies/misc/master/images/obspyck_wadati.png)](https://raw.github.com/megies/misc/master/images/obspyck_wadati.png)

At the moment ObsPyck is tested on Linux and Mac.
[![https://raw.github.com/megies/misc/master/images/obspyck_startup.png](https://raw.github.com/megies/misc/master/images/obspyck_startup.png)](https://raw.github.com/megies/misc/master/images/obspyck_startup.png)

The debugging mode allows access to all internal variables and data.
[![https://raw.github.com/megies/misc/master/images/obspyck_debug.png](https://raw.github.com/megies/misc/master/images/obspyck_debug.png)](https://raw.github.com/megies/misc/master/images/obspyck_debug.png)

## Dependencies
#### Necessary
 * [Python](http://www.python.org/) (2.7)
 * [ObsPy](https://github.com/obspy/obspy) (>= 1.1.0)
 * [matplotlib](http://matplotlib.sourceforge.net/)
 * [Qt](http://qt.nokia.com/) and
   [PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) (both >= 4.4 and < 5)

#### Recommended
 -   external programs (binaries, model data, ..., e.g. for
        [hyp2000](http://earthquake.usgs.gov/research/software/#HYPOINVERSE),
        [focmec](http://www.iris.edu/pub/programs/focmec/),
        [NonLinLoc](http://alomax.free.fr/nlloc/))
 -   [pyproj](http://pypi.python.org/pypi/pyproj) (coordinate system conversion)