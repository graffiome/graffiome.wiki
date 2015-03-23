#####The DOM

* Jquery selectors don't like semi-colons. Escape them using `\\` like this `$('.simplelogin\\:6');`

* The css style {'pointer-events': 'none'} makes elements below the styled elements z-index clickable

* Use `.css({style-name:''})` to delete a style off an element in Jquery

* document.getElementsByClassName() returns an array even if there is only one element

#####Firebase

#####Angular

* The popup itself is an Angular app!  It should be treated like a full fledged angular app for development purposes, but lives within the popup box that appears when the extension is clicked.

#####Chrome

* Beware of callbacks, lots of the functionality that exists for chrome extensions is asynchronous.

#####Testing

* For phantomjs, inject page dependencies in the beforeeach.js script and inject phantom dependencies in the run.js script.