####The Canvas Content Script

#####The Basics

Since the canvas content-script manipulates the DOM and uses the Chrome API, we must stub the chrome object called ```chrome```. To do this, we will use the library ```sinon-chrome```, which requires the library ```phantomjs```.

#####Required Testing Libraries
- mocha
- chai
- phantomjs
- chrome-sinon

#####Phantomjs

Install phantomjs as a global package: ```npm install -g phantomjs```

If the command phantomjs is not found, then find the phantomjs binary and create a sym link to it in your /usr/local/bin:

    sudo ln -s path/to/phantomjs /usr/local/bin/