#### Install the the npm package 

     npm install au-datatable --save

#### Add the plugin in your `main.ts`

    aurelia.use
        .standardConfiguration()
        .plugin('au-datatable') 

#### Require JS:
 
If you are using Require JS, add the following to your <code>aurelia.json.</code>

    {
        "name": "au-datatable",
        "path": "../node_modules/au-datatable/dist/amd",
        "main": "index"
    }

#### JSPM:

    jspm install npm:au-datatable

If you are working with <code>jspm</code> and <code>typescript</code> you'll have to add the following to the <code>paths</code> property in your <code>tsconfig.json</code> file so that the shipped module is known when importing.

    "paths": {
        "au-datatable": ["jspm_packages/npm/au-datatable@{version}"]
    }

Done, installed! [Start with the base component](https://github.com/dtaalbers/au-datatable/wiki/Datatable)!



