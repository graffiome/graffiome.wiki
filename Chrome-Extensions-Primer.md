
This project depends on being able to create a custom plugin for the google Chrome browser and using that plugin to add custom canvas elements on top of the native content.  A general overview of development of Chome extensions is here:

https://developer.chrome.com/extensions/overview    

One important point is that the development work for the extension can be applied in any or all of three different places as necessary:

1. Background - if the extension has processing to do that is not immediately rendered to the page or is is part of the url bar or other content in the browser app but outside the page content.

2. Popup - These are popups or other html elements and scripts to implement the extensions UI outside of the browser window.  A typical use case for this is a login/authentication popup and in fact graffiome does exactly that.

3. Content scripts - As the name implies, these are scripts that directly manipulate the content window of the browser.  The web graffiti functionality of graffiome is implemented through a content script.

As of March 2015, graffiome is using the latest stable Javascript APIs for Chrome extensions.  Documentation for the relevant APIs can be found here:

https://developer.chrome.com/extensions/api_index

