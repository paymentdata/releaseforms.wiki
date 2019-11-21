Welcome to the ReleaseForms wiki!

The purpose of this project is to generate PCI Compliant releaseforms as changes are made.

One solution is to capture the webhook payloads that Github publishes on `push` events, and render a template from that data. (this would be sufficient in a `CD`'ed environment)



This is the current internal format:

![template format](https://akimbostore.blob.core.windows.net/wikithings/format.PNG?sp=r&st=2019-11-04T15:05:21Z&se=2021-11-04T22:05:21Z&spr=https&sv=2019-02-02&sr=b&sig=D1Uy1HEbxY8x5jhbfXpWMXHslosNa7qeVK%2Bl%2BF3MWXg%3D)


This is an example of the template, populated with some dummy data:

![example](https://akimbostore.blob.core.windows.net/wikithings/example.PNG?sp=r&st=2019-11-04T15:07:26Z&se=2021-11-04T22:07:26Z&spr=https&sv=2019-02-02&sr=b&sig=4Ftvshu5CdvXoH8%2BSVekYiz2O%2BFuiwwuiYhXc%2FoWN5E%3D)