Issues:
1. ~only Support gray DICOM files currently. Need add self-implementation to replace getInterpretedData for RGB data.~ 
2. ~Figure out how to debugging production build with Source Map and breakpoint. It ever succeeded but somehow it does not work for now.~ (it works on GitHub pages now)
3. ~[Issue] Using [`http-server`](https://www.npmjs.com/package/http-server) to load build folder for testing locally fails. Some requested files are `404 not found`. Whatever `homepage` is set or not.~ just use `http-server -c-1` (disable cache).
4. ~[Note] To load extension locally, `homepage` should be commented. Otherwise, the generated `build/index.html` will want to use `/dicom-web-http://127.0.0.1:8080/dicom-web-viewer/static/` but no this path in local filesystem. The debugger works in chrome extension locally now. So the build submitting to chrome store may need to ignore this `homepage` too.~
5. 2018 version daikon (also pydicom, mango desktop/web, ITK-SNAP & slicer) will show inversed color for some MONOCHROME1 DICOM (with Pixel Representation=0?), but the latest 2019 version daikon (also miele-lxiv & https://fnndsc.github.io/ami/#viewers_upload) does not. E.g. CR-MONO1-10-chest.dcm on https://barre.dev/medical/samples/. p.s. 2019 ver. is used and its side effect is PALETTE COLOR becomes unsupported since unknown bug (throw exception for getInterpretedData).  

[~_**`test`**_~](http://ric.uthscsa.edu/mango/mango.html)

`abc`


Other useful utility:
- http://ric.uthscsa.edu/mango/mango.html Desktop app, Win/macOS/Linux, closed source. But  we use its open source dicom engine, daikon
- http://rii.uthscsa.edu/mango/papaya/ Web (this and above one are both left and right reversed, comparing to others, why?), already converting pixel value to Hounsfield scale/unit as y value
- https://fnndsc.github.io/ami/#viewers_upload is another referenced Web tool which is able to switch frames and it is based on [cornerstone.js](https://github.com/cornerstonejs/cornerstone). However, it can not render DICOM files with missing TransferSyntaxUID.
- https://www.slicer.org/ Win/macOS/Linux Desktop 3D Slicer app which can view DICOM, open source, [src](https://github.com/Slicer/Slicer). It can view a different orientation, axial, sagittal, coronal. ITK/kipware related.    
- (201910 update): https://apps.apple.com/us/app/miele-lxiv/id988332475?mt=12 miele-lxiv, Mac Desktop DICOM viewer app. Open source. https://github.com/bettar/miele-lxiv  
- (2020 update): http://www.itksnap.org/pmwiki/pmwiki.php, ITK-SNAP, 3D, Win/Mac/linux desktop. open source. 
- (2021): https://boxdicom.com/ web
- (2021): https://nroduit.github.io/en/ cross desktop app. Not test yet. https://github.com/nroduit/Weasis

Samples:
- ~~http://www.barre.nom.fr/medical/samples/~~. https://barre.dev/medical/samples/