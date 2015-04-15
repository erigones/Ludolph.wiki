#### Why name Ludolph?

First Ludolph was written for Raspberry Pi, so naming bot after Ludolph transcendental number (π) was the first choice...

#### How to set avatar?

This is functionality available only to admin users. Ludolph has pre-defined list of available avatars, which you can see by running command:

    avatar-list

Selected avatar can be set by running command:

    avatar-set ludolph.png

You can define specific directory where you have stored your own avatar files. To do so just specify absolute path in configuration option:

    avatar_dir =

#### Can I create plugin for Ludolph?

Yes, absolutely. Ludolph support 3rd party plugins, you can read more in article [[How-to-create-plugin]]