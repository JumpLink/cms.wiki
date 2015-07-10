# API
All API's are available via REST and WebSockets, they are defined in controllers, you find theme in [api/controllers](https://github.com/JumpLink/cms/tree/master/api/controllers).
## CMS
API to get Informations about the CMS like version number and more.  
### setup
Not yet implemented

URL: /config/setup

### infoUser
Information about the CMS for normal visitors / users.

#### Request
parameters: No parameters

URL: /cms/infouser

#### Response

Format: json

Example:

    { 
      version: '0.1.0',
      license: 'MIT',
      runtime: { title: 'iojs', version: 'v2.0.0' },
      config: { environment: 'development', port: 1327 }
    }

### infoAdmin
Information about the CMS only for super admins.

Request parameters: No parameters

URL: /cms/infoadmin

Format: Json

## Config
API to get the site configuration like email address, passwords, ect for a specific domain / site.
### setup
Not yet implemented

URL: /config/setup

### find

#### Request

Parameters: No parameters

URL: /cms/infouser

#### Response

Format: Json

Example:

    {
        paths: {
          public: '/home/cms/public',
          fallback: 'fallback',
          sites: 'sites',
          members: 'assets/images/members',
          gallery: 'assets/images/gallery',
          timeline: 'assets/files/timeline',
          files: 'assets/files',
          uploads: 'uploads',
          tmp: '/home/cms/public/.tmp',
          config: '/home/cms/config',
          controllers: '/home/cms/api/controllers',
          policies: '/home/cms/api/policies',
          services: '/home/cms/api/services',
          adapters: '/home/cms/api/adapters',
          models: '/home/cms/api/models',
          hooks: '/home/cms/api/hooks',
          blueprints: '/home/cms/api/blueprints',
          responses: '/home/cms/api/responses',
          views: '/home/cms/views',
          layout: '/home/cms/views/layout.ejs'
        },
        email: 'example@mail.io',
        host: 'www.dev.de'
    }