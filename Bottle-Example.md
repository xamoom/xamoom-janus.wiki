This example shows howto tranfer a dummy Post object including an autor, as relation that is also included, as a valid json:api message. 
In this example we implement a dummy Post class and also a dummy Author class, which we want to surve via json:api.

```python
class Author():
    """
    Dummy class that we use in that example.
    """
    def __init__(self):
        self.id = 1
        self.first_name = "Bruno"
        self.last_name = "Hautzenberger"

class Post():
    """
    Dummy class that we use in that example.
    """
    
    def __init__(self):
        self.id = 1
        self.author = Author()
        self.content = "I love to write posts!"
        
    @classmethod
    def get_by_id(self,entity_id):
        #TODO really load the entity by id from your database.
        
        #for demo purpose we return a new entity, which already has dummy content
        entity = Post()
        return entity
```

Next we have to implement message classes, which define how our Post and Author objects map to the json:api messages. These message classes have to inherit from janus.DataMessage and all attributes have to contain a janus.Attribute, which defines the actual mapping between the object attributes and the json:api message members.
To make this possible you have to initialize each Attribute with with at least these arguments:
* **value_type** - The type of this attribute. So this can either be simple built-in Python types like int, str, long, float, which would result in json:api attributes, or another message class, which would result in a json:api relationship.
* **name** - This will be the name of this attribute or relationship in the json:api message.
* **mapping** - The attribute of the Python object, that will be mapped, containing the value for this json:api message attribute. 
* **key_mapping** - This is only needed for relationships. The attribute of the Python object, that will be mapped, containing the id, or ids, of the objects that can be accessed using the attribute in mapping. So in the case of the Author example this will return only the id of the referenced Author object.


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

Now all we havte to do is to implement a Bottle app with a GET handler as we always would add a janus jsonapi decorator and return a JanusResponse containing the Post object and the PosttMessage class. From now on Bottle takes care of the whole serving and routing and janus will take of mapping the message and returning a valid json:api message with all the data and relationships as we specified it.

```python
@bottle.route('/posts/<entity_id>', method=['OPTIONS', 'GET'])
@jsonapi(include_traceback_in_errors=is_debug,
         success_status=200,
         before_send_hook=before_send_hook,
         error_hook=error_hook,
         include_relationships=True,
         options_hook=is_options_call)
def get(entity_id):
    """
    Used to return a single entity.
    """    
    #load object by id
    post = Post.get_by_id(entity_id)
    
    #generate response using the post object and the message type it should be mapped to.
    resp = JanusResponse(
                            data=post,
                            message=PostMessage
                        ) 
    
    return resp #simply return the message object. Janus takes care of the rest.
```