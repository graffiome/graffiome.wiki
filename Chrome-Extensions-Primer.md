######Local Storage

To store something in Chrome local storage, you must first "get" the storage object, add or update a key/value pair, and then "set" it. Ex:

    function saveHighlights(ranges){
      chrome.storage.local.get( function (storage) {
        storage[tabUrl] = ranges;
        chrome.storage.local.set(storage, function(){
          console.log('saved highlights');
        });
      });  
    };

