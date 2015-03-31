
  When plz-cms is require()'d for use, a configuration object should be passed
  to the module, as in `var plz = require('plz-cms')(config);` -- Here are 
  basic configuration options for the core component of plz-cms:

    {
      components: {
        admin: false,
        author: false // unused modules can be ommitted to the same effect
      },
      database: {  // Can accept multiple database connections...
        default: { // ...but must have a default Mongo connection
          uri: <your_mongo_uri_here>
        }
      },
      mailer: {    // Can accept multiple mailers ...
        default: { // ...but must have a default address
          service: 'Gmail', // only Gmail supported for now
          address: <your_email_address>,
          password: <your_email_password>
        }
      }
    }

  What components you choose determines the properties of the configuration 
  options passed and the API at your disposal.

### Basic Usage

  Here's a basic configuration including just the *Admin* component:

    var config = {
      modules: {
        admin: true
      },
      database: {
        default: {
          uri: mongodb://localhost:27017/plz-test'
        }
      },
      mailer: {
        default: {
          service: 'Gmail',
          address: name@domain.tld,
          password: some-password
        }
      },
      admin: {
        collection: 'user',
        roles: {
          admin: true,
          user: true
        },
        required: {
          name: 'string',
          email: 'email',
          password: 'password',
          createdAt: 'number',
          modifiedAt: 'number',
          lastLogin: 'number',
          status: 'string'
        }
      }
    };

    var plz = require('plz-cms')(config);
    
    plz.validate.typeAs('string', 'success'); // true