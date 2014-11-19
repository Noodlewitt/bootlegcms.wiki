Hooks are used to launch events on specific actions.
## Registering event
You can register events by adding an event listener:

    \Event::listen('content.update', function($object){
        //do stuff in here - $object will depend on what object you are handling.
    });

## List of possible hooks
* content.update
* content.updated
* content.create
* content.created
* content.edit
* content.edited