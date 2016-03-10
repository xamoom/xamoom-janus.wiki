This example shows how to transfer a dummy Post object including an autor as relationship, that is also included as a valid json:api message. You also see here how to retrieve a [json:api](http://jsonapi.org/) message and map it back to your internal Python object.
In this example we implement a dummy Post class and a dummy Author class, which we want to serve via json:api.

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

Next we have to implement message classes, which define how our Post and Author objects map to the json:api messages. These message classes have to inherit from [janus.DataMessage](https://github.com/xamoom/xamoom-janus/wiki/DataMessages-and-Attributes) and all attributes have to contain a [janus.Attribute](https://github.com/xamoom/xamoom-janus/wiki/DataMessages-and-Attributes) , which defines the actual mapping between the object attributes and the json:api message members.
To make this possible, you have to initialize each Attribute with at least these arguments:
* **value_type** - The type of this attribute. So this can either be simple built-in Python types like int, str, long, float, which would result in json:api attributes, or another message class, which would result in a json:api relationship.
* **name** - This will be the name of this attribute or relationship in the json:api message.
* **mapping** - The attribute of the Python object, that will be mapped, containing the value for this json:api message attribute. 
* **key_mapping** - This is only needed for relationships. The attribute of the Python object, that will be mapped, containing the id, or ids, of the objects that can be accessed using the attribute in mapping. So in the case of the Author example this will return only the id of the referenced Author object.


```python
from janus.janus import DataMessage
from janus.janus import Attribute

class AuthorMessage(DataMessage):
    type_name = "authors" #this will be the value of the json:api property 'type'
    key_id = Attribute(value_type=long,name='id',mapping='id') #this will be the value of the json:api property 'id'
    first_name = Attribute(value_type=str,name='first-name',mapping='first_name')
    last_name = Attribute(value_type=str,name='last-name',mapping='last_name')

class PostMessage(DataMessage):
    type_name = "posts" #this will be the value of the json:api property 'type'
    key_id = Attribute(value_type=long,name='id',mapping='id') #this will be the value of the json:api property 'id'
    author = Attribute(value_type=AuthorMessage,name='author',mapping='author',key_mapping='author.id')
    content = Attribute(value_type=str,name='content',mapping='content') 
```
# Handling GET requests
Now all we have to do is implement a Bottle app with a GET handler as usually but also add a janus @jsonapi decorator and return a JanusResponse containing the Post object and the PosttMessage class. From now on Bottle takes care of the entire serving and routing logic and janus will take care of mapping the message and returning a valid json:api message with all the data and relationships as we specified it.

```python
@bottle.route('/posts/<entity_id>', method=['GET'])
@jsonapi(success_status=200,include_relationships=True)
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

If you now call this API method, it will return you a valid json:api message and return HTTP 200 as status. This message will contain all attributes and the Author relationship, as well as the author message in 'included', like you've specified in the message class.

# Handling POST requests
Now we want to send an object to the api to e.g. create a new post entity. So assume that the client generated a json:api message, that fits your message definition. This message is actually the same as the GET method returned to you.
Because we have already implemented all the classes needed, we now just have to write another API method that gets the message in its body and uses janus DataMessage to map it back to your object.

```python
@bottle.route('/posts', method=['POST'])
@jsonapi(success_status=201,include_relationships=True)
def create():
    #read the message body and parse it back to your message class
    request_message = DataMessage.from_message(request.body.read(),PostMessage)
    
    #now create a new Post object
    entity = Post()

    #update entity attributes, according to mapping, in the Post object
    request_message.update_object(entity) 

    #TODO ... now you need to save your new Post object.
    
    # ...and finally return the saved Post object (this should contain a new id after saving)
    return JanusResponse(
                            data=entity,
                            message=PostMessage
                        ) 
```