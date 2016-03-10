xamoom-janus uses message classes to define how objects and their attributes and relationships are mapped to json:api messages. So you have to write a message class that extends janus.DataMessage for every object you want to use in your API.
Take a look at [this example](https://github.com/xamoom/xamoom-janus/wiki/Bottle-Example) to see it in context with the other parts of janus.

Every DataMessage needs to have at a member called "type_name", which contains only the name of the type in json:api, also an id member (key_id), which defines the mapping to the id member in the internal object.

```python
class PostMessage(DataMessage):
    type_name = "posts" #this will be the value of the json:api type property
    key_id = Attribute(value_type=long,name='id',mapping='id') #this will be the value of the json:api id property
```

Every other member should contain an Attribute object, which defines the mapping to all the attributes and relationships of the internal object.
To make this possible, you have to initialize each Attribute with arguments:
* **value_type** - The type of this attribute. So this can either be simple built-in Python types like int, str, long, float, which would result in json:api attributes, or another message class, which would result in a json:api relationship.
* **name** - This will be the name of this attribute or relationship in the json:api message.
* **mapping** - The attribute of the Python object, that will be mapped, containing the value for this json:api message attribute. 
* **key_mapping** - This is only needed for relationships. The attribute of the Python object, that will be mapped, containing the id, or ids, of the objects that can be accessed using the attribute in mapping. So in the case of the Author example this will return only the id of the referenced Author object.
* **required** - A boolean flag that defines if this attribute has to be set in every case. Will raise an exception if this attribute is not set. Default:False
* **read_only** - A boolean flag that defines if this attribute is read only. This means on updating an object from an incoming message, janus will not write this value to the attribute of the object, keeping the value as it was. Default:False
* **write_only** - A boolean flag that defines if this attribute is not send in responses, but will be used to update the internal Python object from an incoming message.

**HINT:** You can use properties, attributes or even methods without paramters for mapping and key_mapping. Furthermore you can chain this mapping path using a '.'. An example: To get the id of an object, stored in a property called author, you can use `author.id` in key_mapping. This will first get the Author object from the author attribute and then get the id using the id attribute of this author object.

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