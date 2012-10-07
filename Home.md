## Description
ObsPyck is a GUI application that is intended to
cover the tasks in a standard analysis workflow for seismic events
in seismological observatory practice. To achieve this
ObsPyck heavily relies on several ObsPy modules.

#### Data Retrieval
ObsPyck can connect to different servers
(via [obspy.seishub](http://docs.obspy.org/packages/obspy.seishub.html),
[obspy.arclink](http://docs.obspy.org/packages/obspy.arclink.html) and
[obspy.fissures](http://docs.obspy.org/packages/obspy.fissures.html)), automatically fetches waveforms and metadata
(instrument responses, station coordinates) for given time span and
network/station IDs and shows all fetched data in a fully
interactive screen. Waveform data can also be visualized in
form of spectrograms. There is also support for local files
(all file formats recognized by ObsPy, metadata has to be supplied
in either Dataless SEED or XSEED).

#### Data Analysis
ObsPyck can then be used to set P and S
wave picks as well as set amplitude maxima/minima for magnitude
estimation. These pick data can then be used to run various
external programs (e.g.
[Hypo Inverse 2000](http://earthquake.usgs.gov/research/software/#HYPOINVERSE),
[NLLoc](http://alomax.free.fr/nlloc/),
[FocMec](http://www.iris.edu/software/downloads/processing/)) that are addressed via system calls. Local magnitudes are
calculated using ObsPy (including instrument corrections with
fetched response information). The resulting event location and
additional information is displayed together with station
magnitudes and locations and in an interactive map. It is
also possible to fetch and visualize event data for all events that
are already present in the [SeisHub](https://github.com/barsch/seishub.core) database (see also [SeishubExplorer](https://github.com/krischer/SeishubExplorer)).

#### Upload of Results
Finally the event results can be
transformed to a XML document (structurally close to
[QuakeML](https://quake.ethz.ch/quakeml)) and uploaded to the connected SeisHub server.

## Dependencies
#### Necessary
 * [Python](http://www.python.org/) (>= 2.5)
 * [ObsPy](https://github.com/obspy/obspy) (revision >= 1800)
   * obspy.core
   * obspy.seishub or obspy.arclink or obspy.fissures (or a waveform plugin for local
files)
 * [matplotlib](http://matplotlib.sourceforge.net/) (>= 0.98.1)
 * [Qt](http://qt.nokia.com/) and
   [PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/intro) (both >= 4.4)

#### Recommended
 - ObsPy
   - obspy.signal (magnitude estimation, filtering of seismograms)
   - obspy.seishub (fetching data, uploading event data)
   - obspy.arclink (fetching data)
   - obspy.fissures (fetching data)
   - obspy.imaging (plotting spectrograms, visualizing focal
        mechanisms)
 -   [lxml](http://codespeak.net/lxml/) (reading/writing xml files)
 -   external programs (binaries, model data, ..., e.g. for
        [hyp2000](http://earthquake.usgs.gov/research/software/#HYPOINVERSE),
        [focmec](http://www.iris.edu/pub/programs/focmec/),
        [NonLinLoc](http://alomax.free.fr/nlloc/soft5.00/NonLinLoc_main.html#Getting_Started_-_Download_the_NonLinLoc))
 -   [pyproj](http://pypi.python.org/pypi/pyproj) (coordinate system conversion)


 

For further information or questions write to
[[obspy-users] mailing list](mailto:users@obspy.org) or open an [issue](https://github.com/megies/obspyck/issues).