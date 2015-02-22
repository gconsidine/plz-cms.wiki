Explanation forthcoming ...

```
var PlzConfig = {
  modules: {
    admin: true
  },
  database: {
    default: {
      uri: process.env.PLZ_MONGO_URI // Location of your Mongo database
    }
  },
  mailer: {
    default: {
      service: process.env.PLZ_MAIL_SERVICE, // 'Gmail' only supported for now.
      address: process.env.PLZ_EMAIL_ADDRESS, // An email address to send admin mail from
      password: process.env.PLZ_EMAIL_PASSWORD // Password associated with the address
    }
  },
  admin: {
    collection: 'admin',
    roles: {
      admin: true,
      user: true
    },
    required: {
      name: 'string',
      email: 'email'
    }
  }
};

module.exports = PlzConfig;
```