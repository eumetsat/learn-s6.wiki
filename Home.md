![banner](https://gitlab.eumetsat.int/eumetlab/oceans/ocean-training/tools/frameworks/-/raw/main/img/Standard_banner.png?ref_type=heads)

# About the learn-s6 module

### About Sentinel-6

The Sentinel-6 altimetry (or surface topography) mission, uses radar altimetry, supported by a suite of other measurements, to provide measures of the height of the Earth's surfaces. This includes the ocean, where Sentinel-6 altimetry data is used to derive products relating to sea surface height, wind, and waves. In combination with other altimeters, the Sentinel-6 altimetry missions provides insight in to ocean physics, and vital inputs for weather forecasting.

The Poseidon-4 altimeter emits burts of electromagnetic radiation in the *c* and *ku* radar bands, and subsequently records the patterns of their waveforms as they are reflected from the surface of the Earth. These waveforms give us invaluable information about the sea-surface topography. Poseidon-4 provides an along track resolution of 300m resolution, at 1Hz and 20Hz frequency.

Further information on the sensor and its data can be found in the <a href="https://user.eumetsat.int/data/satellites/sentinel-6" target="_blank">Sentinel-6 section of our User Portal</a>.

<hr>

<hr>

### Module outline

The **learn-s6** module consists of a collection of Python-based Jupyter notebooks designed to demonstrate the capability of the Poseidon-4 altimeter and its supporting instrumentation, as carried by the Sentinel-6 satellite, and to help users begin to work with its data at level-1B and level-2. The module will introduce you to:

* the specifics of the Poseidon-4 altimeter
* the ways in which you can access Poseidon-4 data
* the parameters that Poseidon-4 provides at level-1b and level-2
* approaches to working with Poseidon-4 data in common use cases

<hr>

### How to use this material

This module is based around a series of <a href="https://jupyter.org/" target="_blank">Jupyter Notebooks</a>. These support high-level interactive learning by allowing us to combine code, text descriptions and data visualisations. If you have not worked with Jupyter Notebooks before, please look at the

<a href="./working-with-python/Intro_to_Python_and_Jupyter.ipynb" target="_blank">Introduction to Python and Project Jupyter</a> module to get a short introduction to their usage and benefits. Refer to this module's **README** for further information on how to set up Jupyter.

This module is split in to two parts, designed for:
* <font color="#229954">**introductory users**</font>, who have basic knowledge of Python and are new to using Poseidon-4 data
* <font color="#DC7633">**advanced users**</font>, who may be looking into more advanced use cases for the data.

There is a suggested order in which to access the notebooks, and pre-requisites where applicable are listed at the top of each notebook. However, not all notebooks may be relevant for every user, so we have tried to make each one as self contained as possible.

<hr>

### Learning outcomes

From this module, you can expect to learn:
* How to access Sentinel-6 data from both FTP and the EUMETSAT data services
* The general file structure of Sentinel-6 products, and how to read them using Python
* How Sentinel-6 captures waveforms, and how these are used to derive geophysical products
* How to visualise Sentinel-6 data products, applying appropriate flags and quality levels
* The limitations and uncertainties associated with Sentinel-6 products

<hr>