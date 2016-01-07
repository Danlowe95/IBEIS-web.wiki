## Libraries we are currently using:
###ngFlowGrid: https://github.com/eisneim/ngFlowGrid
ngFlowGrid is used to create the image grid in thumbnail mode, pictured here: ![thumbnail](http://i.imgur.com/yFJRmw5.png)

###Photoswipe: http://photoswipe.com/
Photoswipe is the fullscreen image viewer that allows you to click an image and see the full image, instead of just the thumbnail.  It allows easy scrolling through your current gallery of images. A picture: ![photoswipe](http://i.imgur.com/rj32L1p.png)
Note: We originally implemented the default photoswipe, but swapped to using ng-photoswipe (https://www.npmjs.com/package/ng-photoswipe) which made it very easy to use in angular.

###Smart Table: http://lorenzofox3.github.io/smart-table-website/
Smart Table is being used for the table-view of the site because it allows for very easy sorting, searching, and navigation of table data.  It is basically an extension of the HTML table and is easy to use. Simple implementation: ![](http://i.imgur.com/uVKGU44.png)

###Maps: https://github.com/angular-ui/angular-google-maps
This library is being used to display the map in map view.  We've run into a few issues with loading the map, but overall it was easy to implement and should be easy to work with.  Image: ![](http://i.imgur.com/QTvTW3j.png)


##Libraries that we attempted to use, but discarded:
###angular-grid: https://github.com/s-yadav/angulargrid
This worked very well, but had compatibility issues running alongside photoswipe.  Angular-grid is a great option, specifically because it provides animations on load and page resize which look nice.  If we decide against using photoswipe, we should consider using this over ngFlowGrid.

###Angular cards: https://material.angularjs.org/latest/demo/card
Our original plan for the thumbnail view, this built in library did not display as we wanted, so we looked elsewhere.  I'm sure with proper customization it could work to fit our needs, but currently ngFlowGrid does what we want with no hassle.



