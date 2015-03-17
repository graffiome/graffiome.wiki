

###### proposed Firebase integration

var currentTab = tabUrlHashFn()
var user = userIDFn()

var f = new Firebase('https://dazzling-heat-2465.firebaseio.com/web/data/sites/' 
      + currentTab + '/' + user);
f.set( canvasDate );


######Proposed Firebase Data Structure
    var data = {

      sites: {

        hashedUrl1: {
          auth.uid : serializedCanvasData,
          auth.uid : serializedCanvasData,
          auth.uid : serializedCanvasData
        },

        hashedUrl2: {
          auth.uid : serializedCanvasData
        }
      }
    };