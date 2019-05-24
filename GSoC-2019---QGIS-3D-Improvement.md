Wiki Page for [GSoC 2019 - QGIS 3D Improvement](https://summerofcode.withgoogle.com/projects/#5265985207009280)

# Detail

* Name: Ismail Sunni [@ismailsunni](github.com/ismailsunni)
* Mentor 1: Martin Dobias [@wonder-sk](https://github.com/wonder-sk/)
* Mentor 2: Peter Petrik [@PeterPetrik](https://github.com/PeterPetrik)

* Repository: https://github.com/ismailsunni/QGIS/
* Twitter: [@ismailsunni](https://twitter.com/ismailsunni)
* Blog: [Codemath](https://codemath.wordpress.com/)

# Proposal
## Title
QGIS 3D Improvement: On Screen Navigation, Bookmarks, Rendering Point Feature as Billboard, and Measuring Tool
## Idea
QGIS 3D is a great feature that has been introduced in QGIS 3.0 in 2018. It is still missing some features that are needed or can be helpful for the user though. In this project, I will work on 4 improvements to fill that missing features:
1. On Screen Navigation [GitHub Issue](https://github.com/ismailsunni/QGIS/issues/1)

    Currently, we can control the 3D map view by using some shortcuts and mouse. The idea is adding new tool in the 3D map view to control the view by using an on screen button. It will help new user to navigate or control. The features of the on screen navigation are:
   - Zoom control (in and out)
   - Titling with + and -
   - Rotate the view circle
2. Bookmarks
   
   Bookmarking the 3D can be useful if the user want to save a specific view and view it later without needing to navigate again. In this improvement, I will implement the same functionalities as in the normal (2D) view, which are:
   - Bookmark current view / new bookmark
   - Show all bookmarks as a list then user can go to specific bookmark, rename it, or delete it.
3. Rendering Point Feature as Billboard

   This improvement will enable QGIS to render a point feature as a billboard. Billboard means that the object will always face to the camera. The use case would be showing icon in a location (e.g. showing the name of a place with an icon)
In this feature, user will need to specify how the billboard will be seen. Basic use case will be:
   - Choose the point layer that needs to be styled/rendered as billboard
   - Set the style of the point, some options would be
      - Style with icon or default shape (e.g. rectangle)
      - Set the size, color, and opacity of the icon or shape
      - Set text or label
      - Allow leader lines between point feature and billboard, with a configurable vertical offset (best also data-defined). It would help better locate the position of the actual feature.
4. Measuring Tool
   
   Currently, QGIS has a measuring tool in 2D but not in 3D view. I will implement the measuring tool in the 3D view with the z (height) value consideration. The point that will be taken into account is in the one on the foremost object in the 3D view.
   
   The workflow and the features will be more or less the same as the 2D measuring one, but in this case for 3D. The workflow would be user click the starting point and then click to the next point and QGIS will show the distance (or sum of the distances).
