# NeDB
Store user data on the user computer.

## Install 
```
npm install --save-dev @types/nedb
```

**Note SystemJS**:

You need to tell SystemJS where to find nedb. To do that, add the following line to the map object in systemjs.config.js (this assumes you specified an 'npm' path in the 'paths' object):

```
'nedb': 'npm:nedb/browser-version/out/nedb.min.js'
```

**Note Angular2**:

To use the Datastore into Angular2 you need to import it:
```
import * as Datastore from 'nedb';
```

## API
[Documentation](https://github.com/louischatriot/nedb)

### Creating/loading a database

```
var Datastore = require('nedb')
  , db = new Datastore({ filename: 'path/to/datafile', autoload: true });
```
[learn more](https://github.com/louischatriot/nedb#creatingloading-a-database)
