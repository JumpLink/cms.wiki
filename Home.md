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

    { version: '0.1.0',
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
API to get the site configuration like email address, passwords, ect for a specific domain.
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
        public: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/public',
        fallback: 'fallback',
        sites: 'sites',
        members: 'assets/images/members',
        gallery: 'assets/images/gallery',
        timeline: 'assets/files/timeline',
        files: 'assets/files',
        uploads: 'uploads',
        tmp: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/.tmp',
        config: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/config',
        controllers: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/controllers',
        policies: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/policies',
        services: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/services',
        adapters: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/adapters',
        models: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/models',
        hooks: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/hooks',
        blueprints: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/blueprints',
        responses: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/api/responses',
        views: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/views',
        layout: '/home/jumplink/Projekte/magento-sailsjs-bugwelder3/v2/views/layout.ejs' },
        email: 'pascal@jumplink.eu',
        host: 'www.nvc-dev.de'
    }