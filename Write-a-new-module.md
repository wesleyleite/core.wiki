Write a new module is very simple, the goal is to further improve.

is not diferent of creating a module in python, just only follow the declaration default to start your own module.

## Declaration default

this is the declaration mandatory default.

**\__init\__.py**
```python 
# *-* coding: utf-8 *-*
from flask import Blueprint, jsonify
''' your imports here '''
from ..auths import *

BMODULE_NAME = Blueprint('BMODULE_NAME', __name__, 
                    template_folder='')

```
BMODULE_NAME -> is custom name, your choise.

The module name is set to the name of your directory, caution about the choice of name this may be in use, all modules can be found in internal 'core' directory.

```
./core
    |_ core
            |_ BMODULE_NAMES
            |_ cpus
            |_ mems
......................... more
```

all directory module name must have let 's' on the end name, just to make sure there is no conflict.

Below a small example of a module, with route and output.

**\__init\__.py**
```python 
# *-* coding: utf-8 *-*
from flask import Blueprint, jsonify
from ..auths import *

BMODULE_NAME = Blueprint('BMODULE_NAME', __name__, 
                    template_folder='')

''' route no login required '''
@BMODULE_NAME.route('/BMODULE_NAME/im', methods=['GET'])
def im_is():
     return jsonify(im='core')

''' route with login required '''
@BMODULE_NAME.route('/BMODULE_NAME/develop', methods=['GET'])
@auth.login_required
def whodevelop():
     return jsonify(develop='no exists')

```
save this file in BMODULE_NAMES's directory, as previously oriented.

on root core found file **modules.sh** it receives as parameter the directory name (our module), will speak to the core load this module, through two entrances.

the register of blue_print in blue_register.py and import module in imports.py.

```bash
$ ./modules.sh add BMODULE_NAMES
```

to test your call just start the application and use your web browser or command line.
```bash
$ curl -X 'GET' http://localhost:5000/BMODULE_NAME/im
{
  "im": "core"
}

# develop login required 

$ curl -X 'GET' http://localhost:5000/BMODULE_NAME/develop
Unauthorized Access

```
## Remove module

To remove a specific module use:

```shell
$ ./module.sh rm BMODULE_NAME
```

To remove all module use:

```shell 
$ ./module.sh rm
```
