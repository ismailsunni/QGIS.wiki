# QGIS 3D Improvement: On-Screen Navigation, Bookmarks, Rendering Point Feature as Billboard, and Measuring Tool

## Google Summer of Code 2019
* Student - [Ismail Sunni](https://github.com/ismailsunni/)
* Mentor 1 - [Martin Dobias](https://github.com/wonder-sk)
* Mentor 2 - [Peter Petrik](https://github.com/PeterPetrik)
* Organization - [OSGeo](http://www.osgeo.org/), [QGIS](https://qgis.org/)
* Developer Community - [QGIS Developers](https://lists.osgeo.org/pipermail/qgis-developer/)

## Abstract
QGIS 3D is a great feature that has been introduced in QGIS 3.0 in 2018. It is still missing some features that are needed or can be helpful for the user though. In this project, I will work on 4 improvements to fill that missing features:

- On-Screen Navigation: help the user to navigate the 3D view
- Measuring Tool: measure distance in 3D view
- Rendering Point Feature as Billboard: show a point feature as a billboard (use case: show icon location and point cloud rendering)
- Bookmarks: help the user to save a 3D view and/or go back to a saved 3D view

## QGIS Before GSoC 2019
* It's possible to navigate in 3D Map View by using mouse or keyboard. It's quite easy to do it unless you are not familiar with it. Just like me. It's easy to get lost and confused. You are not sure which key or movement to zoom, tilt, pan, or rotate the map view.
* There is no way to do the measurement in 3D Map view.
* There is no billboard rendering support for a point in 3D.
* There is no bookmark feature to save a specific scene in the 3D map view. There is only reset view which set the view from the top.


## Changes through this project
* On-Screen navigation is added with these features: zoom in and out, pan, rotate with a compas-like widget, tilt up and down. It will be released in QGIS 3.10.
* 3D Measurement Tool is added to QGIS 3.10.
* ALMOST MERGED billboard
* All featured can be used in QGIS master by building it from source (following [this step](https://github.com/qgis/QGIS/blob/master/INSTALL)) or in the incoming QGIS 3.10 release

## Future opportunities
* Adding z-value difference for the measuring tool between 2 consecutive points
* Add data-driven support for a symbol that is used in the billboard rendering
* Add a vertical line from the feature to the 