First, make sure you have got your [Ludolph bot installed and configured](How to install and configure Ludolph)

***

### Create core plugin

[XMPP Extensions](https://xmpp.org/xmpp-protocols/xmpp-extensions/) can be build into Ludolph core.

1. In directory ludolph/plugins create new file with name of your plugin, eg. `sample.py`
2. Inside create class with same name as your file, it has to be child of LudolphPlugin class

        from ludolph.plugins.plugin import LudolphPlugin

        class Sample(LudolphPlugin):
            ...

3. Each function with decorator `@command` will be a Ludolph command
4. Update Ludolph configuration file with a new section (it can be empty) named same as your file, eg. `[sample]`
5. Reload Ludolph and you can use your plugin.

### Create 3rd party plugin

Other extensions can be created as 3rd party plugin. Creating 3rd party plugin is almost the same as core plugin. Minor difference is that when registering with Ludolph configuration file use whole python path as you woud in import, eg. `[thirdparty.plugin.sample]`

We have prepared [ludolph-plugin-skeleton](https://github.com/erigones/ludolph-plugin-skeleton) repository that contains ludolph-hello-world plugin. Skeleton has a structure of pip installable application (for ludolph-hello-world installation see repository README file). It contains plugin with three sample commands, each using different decorator for sample usage.