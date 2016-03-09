xamoom-janus uses a decorator to turn API methods into json:api methods. You just have to add this decorator to a API method and return a JanusResponse object.
Take a look at [this example](https://github.com/xamoom/xamoom-janus/wiki/Bottle-Example) to see this in context with the other parts of janus.

The decorator accepts the following arguments:
* **include_traceback_in_errors** - Boolean flag that tells janus, if the full exception traceback should be included in an error response or not.
* success_status - The HTTP status this method should return, if it there is no error.
* before_send_hook - A method that will be called right before janus returns the response. This could be used for logging for example.
* error_hook - A method that will be called if an error occurs and right before janus returns the error. This could be used for logging for example.
* include_relationships - Boolean flag that tells janus if relationships should be included in the response or not.
* cached_get_hook - A method that could be used to check if this request with the exact same objects to return is already in cache. This would still load objects, but skip the mapping.
* cached_set_hook - A method janus uses to cache already mapped responses, that later on could be reused.
* options_hook - needed to determine if this is just an OPTIONS request. Ember.js for example send OPTION requests first. If this method returns true janus will only return OPTIONS not executing the methods.

# Example using alls possible arguments:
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

### OLD
Every other member should contain an Attribute object, which defines the mapping to all the attributes and relationships of the internal object.
To make this possible you have to initialize each Attribute with arguments:
* **value_type** - The type of this attribute. So this can either be simple built-in Python types like int, str, long, float, which would result in json:api attributes, or another message class, which would result in a json:api relationship.
* **name** - This will be the name of this attribute or relationship in the json:api message.
* **mapping** - The attribute of the Python object, that will be mapped, containing the value for this json:api message attribute. 
* **key_mapping** - This is only needed for relationships. The attribute of the Python object, that will be mapped, containing the id, or ids, of the objects that can be accessed using the attribute in mapping. So in the case of the Author example this will return only the id of the referenced Author object.
* **required** - A boolean flag that defines if this attribute has to be set in every case. Will raise an exception if this attribute is not set. Default:False
* **read_only** - A boolean flag that defines if this attribute is read only. This means on updating an object from an incoming message, janus will not write this value to the attribute of the object, keeping the value as it was. Default:False
* **write_only** - A boolean flag that defines if this attribute is not send in responses, but will be used to update the internal Python object from an incoming message.

**HINT:** You can use properties, attributes or even methods without paramters for mapping and key_mapping. Furthermore you can change this mapping path using a '.'. For example to get the id of an object stored in a property called author you can use `author.id` in key_mapping. This will first get the Author object from the author attribute and after that get the id using the id attribute of this author object.

This example shows you message definitions for a Post object with a nested author object.
```python
from janus.janus import DataMessage
from janus.janus import Attribute

class AuthorMessage(DataMessage):
    type_name = "authors" #this will be the value of the json:api type property
    key_id = Attribute(value_type=long,name='id',mapping='id') #this will be the value of the json:api id property
    first_name = Attribute(value_type=str,name='first-name',mapping='first_name')
    last_name = Attribute(value_type=str,name='last-name',mapping='last_name')

class PostMessage(DataMessage):
    type_name = "posts" #this will be the value of the json:api type property
    key_id = Attribute(value_type=long,name='id',mapping='id') #this will be the value of the json:api id property
    author = Attribute(value_type=AuthorMessage,name='author',mapping='author',key_mapping='author.id')
    content = Attribute(value_type=str,name='content',mapping='content') 
```