# GSoC QGIS 3D Improvement Week 8 Report
### Detail
Period: 15 July 2019 - 21 July 2019

## Report
1. What did I complete this week?
   - Porting Billboard functionality from my experimental repo[4] to QGIS codebase[1]. Success with a static image, and currently polishing with default symbol (still looks ugly symbol).
   Sample result can be watched below (click and it will play on YouTube):
   [![QGIS 3D Billboard Rendering with Succes Kid (static)](http://img.youtube.com/vi/Dxsu0ZaDd0k/0.jpg)](http://www.youtube.com/watch?v=Dxsu0ZaDd0k "QGIS 3D Billboard Rendering with Succes Kid (static) - Click here to watch")
   [![QGIS 3D Billboard Rendering with Default QgsSymbol](http://img.youtube.com/vi/32Tv7y07vXg/0.jpg)](http://www.youtube.com/watch?v=32Tv7y07vXg "QGIS 3D Billboard Rendering with Default QgsSymbol - Click here to watch")
2. What am I going to achieve for next week?
   - Make the billboard shows symbol from user
   - Polishing
   - Fill 2nd evaluation
3. Is there any blocking issue?
   - It seems, adding an image (not from a file) to the texture is not straight forward.
4. Code
   - Branch for billboard feature [1]
   - Repo for QT C++ billboard [4]
5. Misc
   - N/A

## References
- [1] https://github.com/ismailsunni/QGIS/tree/billboard
- [2] https://github.com/qgis/QGIS/pull/30299
- [3] Project Wiki: https://github.com/ismailsunni/QGIS/wiki/GSoC-2019---QGIS-3D-Improvement
- [4] https://github.com/ismailsunni/qt3d-custom-shader