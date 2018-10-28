Welcome to the DICOM web viewer wiki!

Issues:
- ~Figure out how to debugging production build with Source Map and breakpoint. It ever succeeded but somehow it does not work for now.~ (it works on github pages now)
- Loading build folder to test locally fails. The generated `build/index.html` wants to use `/dicom-web-http://127.0.0.1:8080/dicom-web-viewer/static/` but no this path in local filesystem. 404 not found. 

Other useful utility:
- http://ric.uthscsa.edu/mango/mango.html (Desktop app, Win/macOS/Linux, close source)
- http://rii.uthscsa.edu/mango/papaya/ (Web, already converting pixel value to Hounsfield scale/unit as y value)
- https://fnndsc.github.io/ami/#viewers_upload is another referenced tool which is able to switch frames and it is based on [cornerstone.js](https://github.com/cornerstonejs/cornerstone). However, it can not render DICOM files with missing TransferSyntaxUID.   

Samples:
- http://www.barre.nom.fr/medical/samples/. 