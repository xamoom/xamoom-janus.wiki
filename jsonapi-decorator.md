xamoom-janus uses a decorator to turn API methods into json:api methods. You just have to add this decorator to an API method and return a JanusResponse object.
Take a look at [this example](https://github.com/xamoom/xamoom-janus/wiki/Bottle-Example) to see it in context with the other parts of janus.

The decorator accepts the following arguments:
* **include_traceback_in_errors** - Boolean flag that tells janus, if the full exception traceback should be included in an error response or not.
* **success_status** - The HTTP status this method should return, if there is is no error.
* before_send_hook - A method that will be called right before janus returns the response. This could be used for logging for example.
* **error_hook** - A method that will be called if an error occurs just right before janus returns the error. Could be used for the purposes of logging, etc.
* **include_relationships** - Boolean flag that tells janus if relationships should be included in the response or not.
* **cached_get_hook** - A method that could be used to check if this request with the exact same objects to return is already in cache. This would still load objects, but skip the mapping.
* **cached_set_hook** - A method janus uses to cache already mapped responses, that could be reused later on.
* **options_hook** - A method to determine whether a request is just an OPTIONS request. Ember.js for example sends OPTION requests first. If this method returns true janus will only return OPTIONS not executing the methods.

## Example using alls possible arguments
```python
...
@bottle.route('/_api/v2/admin/<entity_type>', method=['OPTIONS', 'POST'])
@jsonapi(include_traceback_in_errors=is_debug,
         success_status=201,
         before_send_hook=before_send_hook,
         error_hook=error_hook,
         include_relationships=False,
         cached_get_hook=get_cached_response,
         cached_set_hook=cache_response,
         options_hook=is_options_call)
def create(entity_type):
    ...Your code...
```

### Example implementations for all hook methods
```python
def error_hook(status,error_msg,tb):
    """
    Janus Error Hook (error_hook)
    Sets error HTTP status and logs the error.
    Get's executed by janus on every error.
    """
    response.status = status
    
    err_msg = "Error: " + str(response.status) + "\nErrorId: " + str(error_msg.id) + " ErrorCode:" + str(error_msg.code) + "\n" + str(error_msg.title) + "\nDetail: " + str(error_msg.detail) + "\nMeta: " + str(error_msg.meta) + "\nTraceback:" + tb
    
    if status < 500: #not an error
        logging.warning(err_msg)
    else:
        logging.error(err_msg)
    
def before_send_hook(status,message,response_obj):
    """
    Janus Before Send Hook (before_send_hook)
    Sets error HTTP status and logs the response.
    Get's executed by janus after the execution of every
    successful API call, but before sending the response.
    """
    response.status = status
    
def is_options_call():
    """
    Helper to determine if this request is an Options request.
    """
    return (request.method == 'OPTIONS')

def get_object_hash(objects):
    """ used to calculate a hash of an object incl. its content. """
    obj_string = pickle.dumps(objects)
    return hashlib.sha512((obj_string + "|" + request.url).encode('utf-8')).hexdigest()
    
def cache_response(objects,message):
    """ used to cache an response using its base objects content hash as key """
    key = get_object_hash(objects)
    ObjectCache.cache_object(key,message) #Replace ObjectCache with your caching technology. For example memcache.
    
def get_cached_response(objects):
    """ used to get a response message from cache its base objects content hash as key """
    key = get_object_hash(objects)
    return ObjectCache.get_cached_object(key) #Replace ObjectCache with your caching technology. For example memcache.

```