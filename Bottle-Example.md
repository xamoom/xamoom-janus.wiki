This example shows howto tranfer a dummy Post object including an autor, as relation that is also included, as a valid json:api message. 
In this example we implement a dummy Post class and also a dummy Author class, which we want to surve via json:api.

```python
class Author():
    """
    Dummy class that we use in that example.
    """
    def __init__(self):
        self.id = 1
        self.name = "Bruno"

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
   