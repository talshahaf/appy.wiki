## Installation  
1. Install apk and run.  
2. Wait for the initialization to complete (See [initialization indicator][indicator ref]) or follow the initialization process in [Logcat][logcat tab ref].  
<!-- This is unused since android 12  
3. Correct widget size.  

## Correcting widget size  
In order to draw elements, the widget actual dimensions must be known.  
Unfortunately, on some devices widget providers report wrong widget dimensions (width and height are off by some factor), which causes incorrect drawing of elements.  

### Using the [correction widget][correction example ref]  
1. Add correction.py from examples dir using the [files tab][files tab ref].  
2. Create a new appy widget and make it as large as possible.  
3. Select correction.  
4. Adjust the rectangles until they match.  
5. Apply the correction using the bottom right button.  

### Using [settings][settings tab ref] (manual)  
Change the correction factors manually.  -->


[indicator ref]: App#indicator  
[logcat tab ref]: App#logcat-tab  
[correction example ref]: Examples#correction  
[files tab ref]: App#files-tab  
[settings tab ref]: App#settings-tab  
