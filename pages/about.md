---
title: About
layout: about
permalink: /about.html
# include CollectionBuilder info at bottom
credits: true
# featured-image value can be one objectid for a photo object in this collection, a relative path to an image in this project, or a full url to any image. If left blank, no featured image will appear at top of About page.
about-featured-image: demo_031
# set background-position for featured image, "center", "top", "bottom"
position: bottom
# major heading to display over featured image
heading: About the Collection
# paragraph text below heading in featured image
sub-heading: 
# additional padding added to the feature to increase size. Give value in em or px, e.g. "5em".
padding: 6em
# Edit the markdown on in this file to describe your collection
# Look in _includes/feature for options to easily add features to the page
---

## About this Project

This project documents extant structures built by the Civilian Conservation Corps in Tennessee State Parks. While intended to be a comprehensive listing, certain structures are excluded as exceptions. One such structure type are water fountains.
<!--Fix placeholder image (with one from Big Ridge or Pickett)-->
{% include feature/image.html objectid="ccc-cm-mh-2" width="75" %}
Fountains are prevalent throughout the parks, but certainty around their origins is mixed, so they have been excluded from the official collection.

Upon initially setting out to complete this project, I was somewhat naive about the extent of truly "extant" structures present in Tennessee's State Parks. There are two categories of structures that challenge the connotation of "extant" as not only existing but also having escaped the ravages of time. 

First, many of the structures included in the official listing have undergone significant renovation. In some cases, such as with Big Ridge State Park's cabins, portions of the structures are modern while other portions (in this case the fireplaces and living rooms) have been historically preserved. 

Second, in many cases no preservation has been completed and the structures are in such a poor and incomplete state that they need to be defined as "ruins" rather than "extant" structures. These are not included in the final inventory but are instead documented as a separate category. This is particularly true of many of the structures found in CCC camps, like barracks and other structures that were intended to be temporary.

Because the condition of many of the structures I encountered was poorer than expected, my criteria for inclusion in the listing became looser than I initially intended. Walls have been included in the inventory as for some parks, like Booker T. Washington, they were some of the few structures left. Removing them would decrease the number of parks represented in the project. 

I welcome feedback and comments on the inventory, photographs, and metadata I have shared on this site. Please get in touch with me at mhale16@utk.edu. This work was completed during a six-month faculty development leave supported by the University of Tennessee at Knoxville in the fall of 2026. I also benefitted from inclusion the [CollectionBuilder Digital Librarian Cohort Program](https://collectionbuilder.github.io/community/librarian-incentives.html) that ran in 2025.

## About CollectionBuilder CSV

This collection is built using [CollectionBuilder-CSV](https://github.com/CollectionBuilder/collectionbuilder-csv).

CollectionBuilder-CSV is a "Stand Alone" template for creating digital collection and exhibit websites using Jekyll, given:

- a CSV of collection metadata
- a folder of images, PDFs, audio, or video files

Driven by your collection metadata, the template generates engaging visualizations to browse and explore your objects.
The resulting static site can be hosted on any basic web server.

[CollectionBuilder](https://github.com/CollectionBuilder/) is an set of open source tools for creating digital collection and exhibit websites that are driven by metadata and powered by modern static web technology.
See [CB Docs](https://collectionbuilder.github.io/cb-docs/) for detailed information.

{% include feature/image.html objectid="demo_001" width="75" %} 

<!-- IMPORTANT!!! DELETE this comment and the include below when you are finished editing this page for your collection. The include below introduces about page features. They will show up on your collection's about page until you delete it.  -->
{% include cb/about_the_about.md %} 
