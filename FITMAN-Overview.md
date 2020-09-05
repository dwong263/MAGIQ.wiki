# Overview

FITMAN is a program used to post-process and fit MR spectra collected *in-vivo*. With FITMAN, you can:

* read and convert spectroscopy files generated from GE, SIEMENS, and VARIAN scanners
* perform post processing of MR spectra to remove eddy current artifacts and restore a Lorentzian lineshape
* perform subtraction of macromolecule resonances
* remove residual water signal
* fit spectra (including fitting of water suppressed and unsuppressed data)
* generate SPICeS and BARSTOOL compatible *.out files

Ultimately, it is a comprehensive processing and analysis package for quantification of
in-vivo NMR spectroscopy data in either the time domain or frequency domain. Although the
included fitting routines have been used in our laboratory now for several years, the
software is still undergoing occasional changes and improvements.

These are the acquisition and fitting steps that FITMAN aids with:
<p align="center">
<img src="images/fitman/ch1_overview.png">
</p>

The **FITMAN User Guide** is divided into two chapters.

* Chapter 1: Practical Short Echo-Time <sup>1</sup>H MR Spectroscopy: A Method of Data Acquisition and Analysis
  * [Summation of FIDs](../wiki/FITMAN-Chapter-1.1)
  * [Preprocessing Lineshape Correction](../wiki/FITMAN-Chapter-1.2)
  * [Macromolecule Removal](../wiki/FITMAN-Chapter-1.3)
  * [Water Removal](../wiki/FITMAN-Chapter-1.4)
  * [Fitting Spectra](../wiki/FITMAN-Chapter-1.5)
* Chapter 2: fitMAN Spectral Fitting
  * [Mathematical Model](../wiki/FITMAN-Chapter-2.1)
  * [`*.dat` File Format](../wiki/FITMAN-Chapter-2.2)
  * [`*.ges` File Format](../wiki/FITMAN-Chapter-2.3)
  * [`*.cst` File Format](../wiki/FITMAN-Chapter-2.4)
  * [`*.out` File Format](../wiki/FITMAN-Chapter-2.5)
  * [Fitting Data](../wiki/FITMAN-Chapter-2.6)
  * [Further Reading](../wiki/FITMAN-Chapter-2.7)