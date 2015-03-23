
Firebase is a cloud-based server/database provider.  Among other things, Firebase provides realtime database synchronization, thereby allowing multiple users to view and update web canvases on the same site simultaneously.

The Firebase Integration was relatively easy.  Firebase functions as a combined server / ORM / database for us.  This greatly simplified the use in code.  Connection and authentication are handled by fairly simple function calls, ie very similar to this:

    var ref = new Firebase('a_firebase_link_here.com');   
    var callback = function( error, authData) {     
        if (error) {       
            // handle error       
        } else {        
           // send auth token to browser   
        }   
    }    
    ref.authFunction( {username: password}, callback);

The database "schema" is implemented on the fly through the subdirectories of the Firebase link, like:

    var ref = new Firebase('a_firebase_link_here.com/schema/table');   
    ref.child(key).set(value);  //// to set,     
    ref.on('value', data)      /// to get.      
    //  Note this returns more than is typically useful and more sorting typically follows    
