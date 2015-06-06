The detector
============

_What is the Timepix hybrid silicon pixel detector?_

The Timepix detector, developed by the [Medipix2 Collaboration](http://medipix.web.cern.ch), is a device that can visualise radiation. It uses silicon detector technology to convert electrical signals into pictures that can tell us about radiation, including the type, the energy, and how much of it there is.
<!--
The Timepix detector, developed by the [Medipix2 Collaboration](http://medipix.web.cern.ch), is a device that can detect and electronically make measurements of ionising radiation in real-time. It uses a Timepix ASIC (Application Specific Integrated Circuit) to convert signals from radiation that hits its 300 &mu;m-thick silicon sensor into data that can be visualised, allowing the user to essentially _see_ the radiation.
-->

_How does it work?_

The Timepix detector is a silicon detector. Simply put, ionising radiation hitting the silicon sensor of the detector creates clouds of electrical charge that are processed by thousands of tiny readout circuits. These signals are then converted into numbers, which can then be converted into pictures. We can use these numbers and pictures to tell us about the radiation we have measured.

_What is a "pixel"?_

The readout circuits of the Timepix detector are arranged into a 256 &times; 256 grid beneath the silicon sensor. Each of these 65,536 channels can measure the charge caused by the radiation/particles hitting the silicon above it, producing a number. Mapping these numbers to a colour, it becomes possible to make an 256 &times; 256 picture of the radiation consisting of 65,536 "picture elements" or **pixels**. It is these pictures that you will be analysing for CERN@school!

_What do the different pixel colours mean?_

Essentially, the different colours represent different energies of particle. Darker colours mean lower energy; lighter colours mean higher energy. We use the `matplotlib` "hot" colour map to represent the different energies. This is shown below:

![The "hot" colour map used by CERN@school data visualisation.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/hot-colormap.jpg )

**Note**: "blue" means no radiation has been detected. We don't use black to make it easier to see the radiation that has been detected.

The particles
=============

_What do alpha particles look like?_

Alpha particles - helium nuclei with a +2 charge - leave big "blobs" of charge when they interact with the silicon detector. The resultant charge cloud diffuses out from the original point of contact with the detector surface, meaning that many pixels are activated in a circular shape. Some examples are shown in the figure below:

![An alpha particle candidate cluster](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/alpha-examples.jpg )