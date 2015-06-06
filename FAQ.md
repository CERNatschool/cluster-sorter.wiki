The detector
============

_What is the Timepix hybrid silicon pixel detector?_

The Timepix detector, developed by the [Medipix2 Collaboration](http://medipix.web.cern.ch), is a device that can visualise radiation. It uses silicon detector technology to convert electrical signals into pictures that can tell us about radiation, including the type, the energy, and how much of it there is.
<!--
The Timepix detector, developed by the [Medipix2 Collaboration](http://medipix.web.cern.ch), is a device that can detect and electronically make measurements of ionising radiation in real-time. It uses a Timepix ASIC (Application Specific Integrated Circuit) to convert signals from radiation that hits its 300 &mu;m-thick silicon sensor into data that can be visualised, allowing the user to essentially _see_ the radiation.
-->

![A close-up of the Timepix detector.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/timepix-detector-close-up.JPG )

_How does it work?_

The Timepix detector uses the semiconducting element **silicon** to detect radiation/particles. Simply put, ionising radiation hitting the silicon sensor of the detector creates clouds of electrical charge that are processed by thousands of tiny readout circuits. These signals are then converted into numbers, which can then be converted into pictures. We can use these numbers and pictures to tell us about the radiation we have measured.

_What is a "pixel"?_

The readout circuits of the Timepix detector are arranged into a 256 &times; 256 grid beneath the silicon sensor. Each of these 65,536 channels can measure the charge caused by the radiation/particles hitting the silicon above it, producing a number. Mapping these numbers to a colour, it becomes possible to make an 256 &times; 256 picture of the radiation consisting of 65,536 "picture elements" or **pixels** like the example shown below.

![An example of an image from a Timepix data frame.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/example-frame-crookes.png )

The above image was produced from a one second measurement with a Timepix detector placed above one of William Crookes' notebooks. Crookes co-discovered of the radioactive element **Thallium**. In this image you can see the patterns left by alpha, beta, and gamma radiation. It is these pictures like these that you will be analysing for CERN@school!

_What do the different pixel colours mean?_

Essentially, the different colours represent different relative energies of particles detected in a given measurement. Darker colours mean lower energy; lighter colours mean higher energy. We use the `matplotlib` "hot" colour map to represent the different energies. This is shown below:

![The "hot" colour map used by CERN@school data visualisation.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/hot-colormap.jpg )

**Note**: a "blue" pixel in an image means that no radiation has been detected by that pixel. We use this (instead of black) to make it easier to see the pixels that _have_ detected radiation.


The particles
=============

_What do alpha particles look like?_

Alpha particles - helium nuclei with a +2 charge - leave big "blobs" of charge when they interact with the silicon detector. The resultant charge cloud diffuses out from the original point of contact with the detector surface, meaning that many pixels are activated in a circular shape. Some examples are shown in the figure below.

![Examples of alpha particle candidate clusters.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/alpha-examples.jpg )

_What do beta particles look like?_

Beta particles - electrons or positrons - scatter through the silicon sensor, activating a trail of pixels as they do so. These trails can be short or long, straight or curly, depending on the energy of the particle when it hits the silicon. Some examples are shown in the figure below.

![Examples of beta particle candidate clusters.](http://cernatschool.web.cern.ch/sites/cernatschool.web.cern.ch/files/beta-examples.jpg )

_What does gamma radiation look like?_

Gamma radiation - or indeed photons of any energy - only activate one, two, three or four pixels at a time, depending on where the photon hits the silicon relative to a pixel's readout circuit.

_Why don't we classify gamma radiation here?_

Because the patterns from photons are so simple, we can count these automatically with a computer algorithm.

_What other types of particle can we detect with the Timepix detector?_

In principle, any charged particle will produce a pattern in the Timepix detector data. In other CERN@school projects, you'll be looking for protons, muons, heavy ion fragments... and much more!


Classifying particles
=====================

_I've made a mistake. How can I delete a marker I've placed?_

Click on the cross at the top-right of the marker to delete it.

_I can't seem to mark two particles that are very close to each other. What should I do?_

Once you place a marker, a circle appears around it that allows you to move the marker or delete it. Unfortunately this makes it difficult to place another marker on a particle close to the one you have just marked. You can get around this by placing the new marker away from the first one, and then dragging the new marker to where you actually want to place it.

_There's a particle I'm not quite sure about - how should I classify it?_

If a particle doesn't look like the alpha or beta examples we've shown here, you can classify it as an "ambiguous" particle. It will still count towards the analysis and will help us refine how we define alphas and betas, and the errors we quote when counting them.

_I'd like to be able to zoom in on a particle - is this possible?_

Unfortunately this isn't possible with Panoptes yet (though this will be possible in the future). For now, you can zoom in on the image with your browser if you need to.