To start the application, run:<br/>
`python ./multiview_image_explorer.py`

## Loading Data
Select File > Image Manager in the menu to bring up the Image Manager window.<br/>
<br/>
Click "Add image". This will prompt you to add an image and then the corresponding object output image from Ilastik.<br/>
<br/>
Finally, you will be asked to enter a scale factor. This will resize your image for memory reasons.<br/>
_Note_: (Still working on better memory management for this program so that this step is no longer necessary)

Then close the window to begin loading the data.

## Visualizing Ilastik objects
Click "Object Mask" to switch between the microscopy image to the Ilastik object prediction mask.

Clicking on the color block next to each object label will allow you to change the color displayed in the mask. Likewise, clicking on the label will allow you to rename the object class.<br/>
![object list](https://github.com/awedwards/multiview-image-data-explorer/blob/master/images/object_list.PNG)
## Drawing an ROI

To add an ROI, click on the "Add ROI" button in the main GUI window. You can adjust the vertices of the ROI by clicking and dragging them individually. You can adjust the position of the ROI by clicking and dragging within the interior of the ROI. Finally, you can also add more vertices by double-clicking along the edge of the ROI.

## Loading in object data file from Ilastik
Clicking on the "Load analysis file" button will prompt you to select the csv output file from Ilastik.

## Filtering data
Clicking on the "Configure filters" button will bring up a GUI window with a checklist of class labels and ROI objects. Select the combination of object classes and ROIs you want to include in your filter and press "Apply". This will give you a preview of the number of objects in your filter (TODO: add percentage of total objects).<br/>
<br/>
Close out of the window to generate the new object mask based on your filters.

## Exporting filtered data
After filtering, you can save the filtered data to a csv. Click on "Save as..." underneath the Filter button to save.