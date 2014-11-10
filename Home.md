##Introduction

Welcome to the CERN@school Cluster Sorter wiki!

##Installation

###Pre-requisites

You'll need a terminal able to run `Python`. You'll also need the `NumPy`, `SciPy` and `matplotlib` packages installed. On Ubuntu-esque systems, type:

```bash
$ sudo apt-get install python-numpy python-scipy python-matplotlib
```

On Mac systems, use... COMING SOON.

###Getting the code

```bash
$ git clone https://github.com/CERNatschool/cluster-sorter.git
```

##Getting started

###Process the test data
To get you started, we've supplied some data to process with the cluster finding code. The data were obtained at the Royal Institution of Great Britain by placing a CERN@school MX-10 detector next to the notebook of William Crookes, the discoverer of Thallium.

The processing script, `process-frames.py`, runs over the data in the `inputPath` directory and writes the results to the `outputPath` directory. You need to create the latter directory. Let's do this now:

```bash
$ cd cluster-sorter
$ mkdir tmp
```

Then run the processing script with:

```bash
$ python process-frames.py testdata/crookes/ tmp/
```

After a while (depending on the speed of your computer), you should see the following output from the terminal:

```bash
*
*======================================*
* CERN@school - local frame processing *
*======================================*
*
* Input path          : 'testdata/crookes/'
* Output path         : 'tmp/'
*
```

The directory `tmp` should now be full of results, which you can check with:

```bash
$ ls tmp/
clusters  frames  frames.json  klusters.json
```

What you've done here is extract the properties of the data frames and clusters into the `frames.json` and `klusters.json` JSON files (more on [JSON files here](http://www.w3schools.com/json/)) - so we don't have to run the processing code again - and create image files of all the frames and the clusters so you can view them with:

```bash
$ ristretto tmp/frames/ &
$ ristretto tmp/clusters/ &
```

(Press the left and right arrow keys to sift through the images. If you need to install the `ristretto` image viewer, use

```bash
$ sudo apt-get install ristretto
```

at the command line.)


###Make some plots
We can also visualise the different properties of the frames and clusters by making **plots** of the different numbers we've used our code to extract. Again, we've done this for you to start with - try:

```bash
$ python make-plots.py tmp/ tmp/
*
*==============================*
* CERN@school - make the plots *
*==============================*
*
* Input path          : 'tmp/'
* Output path         : 'tmp/'
*
*
* Plotting complete.
* View your results by opening 'tmp//frameplots/' or 'tmp//clusterplots/' in a browser, e.g.
* $ firefox tmp//frameplots//index.html &
* $ firefox tmp//clusterplots//index.html &
```

Follow those instructions and you should be able to see two webpages - one for the frames, one for the clusters - displaying the different plots for the Crookes dataset.

Now that we've plotted the frame and cluster properties, let's try _sorting_ the clusters into different particle types.


###Sorting the test data's clusters

The `sort-clusters.py` Python script sorts the clusters that you've just extracted from the test data. You can run it with the following command:

```bash
$ python sort-clusters.py tmp/ types.json tmp/
```

...and you should get the following output:

```bash
===============================
  CERN@school - Sort Clusters  
===============================
*
* Input path          : 'tmp/'
* Particle JSON       : 'types.json'
* Output file         : 'tmp/'
*
*
* Sorted 199 clusters!
*
* Sorting complete.
* View your results by opening 'tmp//sorted/index.html' in a browser, e.g.
* firefox tmp//sorted/index.html &
```

The webpage that appears in the Firefox browser should present you with a list of clickable particle types, each representing a particle type that the code has sorted the clusters into. Try clicking on each and looking at the different types. Can you spot the patterns? Once you start to look "under the hood" of the code, you'll see how the different types are decided upon.

Good luck!

##Useful links

* [The CERN@school homepage](http://cernatschool.web.cern.ch)