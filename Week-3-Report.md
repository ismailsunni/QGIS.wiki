# GSoC QGIS 3D Improvement Week 3 Report
### Detail
Period: 10 June 2019 - 16 June 2019

## Report
1. What did I complete this week?
   - Implement a concrete class of 3D map tool to understand how it can get the clicked position
   - Use a temporary line layer to store the clicked position
   - Render the line but still has some problem (see blocker)
2. What am I going to achieve for next week?
   - Fixing the rendering issue
   - Implement measurement tool window (re-use the 2D version if possible)
   - Polish the functionalities
3. Is there any blocking issue?
   - Yes, the line is rendered but the color is random and rendered as 2D. The line will be gone if I hide/show another line [2].
     ![Rendering Problem](https://user-images.githubusercontent.com/1421861/59567331-c22b5c00-906c-11e9-808f-0a7e93e8f54a.png)
4. Code
   - Branch in my repo [1]
5. Misc
   - N/A

## References
- [1] https://github.com/ismailsunni/QGIS/tree/measurement-tool
- [2] https://github.com/ismailsunni/QGIS/issues/2#issuecomment-502470762
- [3] Project Wiki: https://github.com/ismailsunni/QGIS/wiki/GSoC-2019---QGIS-3D-Improvement
