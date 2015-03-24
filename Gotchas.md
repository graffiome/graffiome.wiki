#####The DOM

* Jquery selectors don't like semi-colons. Escape them using `\\` like this `$('.simplelogin\\:6');`

* The css style {'pointer-events': 'none'} makes elements below the styled elements z-index clickable

* Use `.css({style-name:''})` to delete a style off an element in Jquery

* document.getElementsByClassName() returns an array even if there is only one element

#####Firebase / Chrome

* Firebase establishes a new connection for each Chrome tab that the user has open.  In this situation it's likely that the users will quickly hit the max number of concurrent connections to a database allowed by Firebase.

    To remedy this, we are changing the part of the app that integrates with Firebase from the Chrome content scripts to the Chrome background.  Therefore we only have one connection to Firebase and gain efficiency in the use of our available Firebase connections.

     Unfortunately, this comes at the cost of a serious side effect. Specifically, when it is the Chrome background instead of the Chrome content scripts that manage the Firebase connections, there is no immediate way to query Firebase for only the relevant canvas data to a particular Chrome tab.  This causes spurious database requests and network spam.

     As a workaround, we are temporarily deprecating functionality where the various users graffiti can be propagated to all users in real time.  Besides being the best technically available solution, we feel that this is not a serious loss in any event.  The core functionality is being able to see other users' saved graffiti as well as being able to see and change the user's own graffiti in real time.  And that functionality hasn't changed.

     In order to restore other users' changes in real time, there needs to be an event system built between the Chrome background and the Chrome content scripts so that the background is able to request only the canvas data it needs from Firebase for the tab that needs it.  We ran out of time before this was done.  This can probably be done without too much difficulty and we recommend that the legacy teams should do it.

* Beware of callbacks, lots of the functionality that exists for chrome extensions is asynchronous.

#####Angular

* The popup itself is an Angular app!  It should be treated like a full fledged angular app for development purposes, but lives within the popup box that appears when the extension is clicked.




#####Testing

* For phantomjs, inject page dependencies in the beforeeach.js script and inject phantom dependencies in the run.js script.

* You cannot write tests inside the callback of ```page.evaluate``` since ```page.evaluate``` runs functions in a mock browser environment.