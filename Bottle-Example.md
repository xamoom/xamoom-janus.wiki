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
    author = Attribute(value_type=AuthorMessage,name='author',mapping='author')
    content = Attribute(value_type=str,name='content',mapping='content') 
