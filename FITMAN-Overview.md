# Overview

FITMAN is a program used to post-process and fit MR spectra collected in-vivo. With FITMAN, you can:

* read and convert spectroscopy files generated from GE, SIEMENS, and VARIAN scanners
* perform post processing of MR spectra to remove eddy current artifacts and restore a Lorentzian lineshape
* perform subtraction of macromolecule resonances
* remove residual water signal
* fit spectra (including fitting of water suppressed and unsuppressed data)
* generate SPICeS and BARSTOOL compatible *.out files

These are the acquisition and fitting steps that FITMAN helps with:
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