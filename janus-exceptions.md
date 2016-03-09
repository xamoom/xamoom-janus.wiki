xamoom-janus takes also care of sending valid json:api error responses. So everytime an error occurs in your application, janus will automatically return an error response. To have more control about this, you can raise specific custom JanusExceptions.

```python
from janus.exceptions import *

raise NotFoundException(detail="A post with this id could not be found", code=12)
```
"detail" and "code" are used in the json:api error response to inform the client in detail about this specific error.

The following exceptions are currently available and result in different HTTP status codes as defined in HTTP standard.

* **BadRequestException** - represents a Bad Request exception (HTTP 400)
* **UnauthorizedException** - represents a Unauthorized exception (HTTP 401)
* **ForbiddenException** - represents a Forbidden exception (HTTP 403)
* **NotFoundException** - represents a not found exception (HTTP 404)
* **InternalServerErrorException** - represents a Internal Server Error exception (HTTP 500)

You can also create your own custom JanusExceptions by extending JanusException like this:
```python
class MyCustomException(JanusException):
    """
    I'm not a teapot (HTTP 218)
    """
    def  __init__(self, detail=None, code=-1, meta = None):
        #just call super with some prefilled information fitting this special type of exception
        JanusException. __init__(self,
            title="I'm not a teapot",
            detail=detail,
            status=218,
            code=code,
            meta=meta)
```