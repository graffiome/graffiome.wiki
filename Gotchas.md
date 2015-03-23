#####The DOM

* Jquery selectors don't like semi-colons. Escape them using `\\` like this `$('.simplelogin\\:6');`

* The css style {'pointer-events': 'none'} makes elements below the styled elements z-index clickable

* Use `.css({style-name:''})` to delete a style off an element in Jquery

* document.getElementsByClassName() returns an array even if there is only one element

#####Firebase

* Firebase establishes a new connection for each Chrome tab that the user has open.  In this situation it's likely that the users will quickly hit the max number of concurrent connections to a database allowed by Firebase.  There is a fix in development to rearchitect the extension so that there is only Firebase connection per user but this is not deployed yet.

#####Angular

* The popup itself is an Angular app!  It should be treated like a full fledged angular app for development purposes, but lives within the popup box that appears when the extension is clicked.

#####Chrome

* Beware of callbacks, lots of the functionality that exists for chrome extensions is asynchronous.

#####Testing

* For phantomjs, inject page dependencies in the beforeeach.js script and inject phantom dependencies in the run.js script.

* You cannot write tests inside the callback of ```page.evaluate``` since ```page.evaluate``` runs functions in a mock browser environment.