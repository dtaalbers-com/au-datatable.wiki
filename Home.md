This plugin was created because I needed a highly customisable aurelia table plugin that works well with server side data. I've looked around but couldn't find anything that suited my needs. So I decided to create my own plugin. 

The plugin can be build on existing html tables and can be used with client- or server side data. The only dependency the plugin has is Aurelia itself. Some components/attributes are needed to run the table and some are optional. The table has minimal styling, but making it pretty is your own responsibility. It is very easy to combine with bootstrap styling though, as you can see in my [my demo](https://apps.dtaalbers.com/au-datatable).

<p> All components have events that are fired by interacting with the table. You are expected to collect the data yourself based on the parameters provided by the plugin. This way you can do everything you want during these events, for example add custom loaders when loading data. For examples on how to do this, you can check out my  server side demo.</p>

#### Get started!
 * [Install and configure the plugin](https://github.com/dtaalbers/au-datatable/wiki/Installation)
 * [Start with the base component](https://github.com/dtaalbers/au-datatable/wiki/Datatable)

Enjoy! Leave a comment if you like it or have improvements. If you find anything wrong, bugs please create an issue [here](https://github.com/dtaalbers/au-datatable/issues)!

