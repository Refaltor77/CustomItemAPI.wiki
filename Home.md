<h1 align="center">🎊 Welcome to the CustomItemAPI wiki 🎊</h1>
<h3>Let’s start by creating our first item ! ❤️</h3>

To create our first item, you will first need to install the plugin in .phar then put it on your server to have access to the features 😜<br>
Alternatively, you should add a small line in ```plugin.yml```
```YAML
depend:
 - CustomItemAPI
```
Let’s start things serious. <br>
To create a you must insert the following uses
```PHP
use Refaltor\CustomItemAPI\Items\BasicItem;
```
CustomItemAPI allows an item creation some items:
```PHP
$item = new BasicItem(new ItemIdentifier(1000,0),"name", "texture name in texture_item.json", /*max stack size*/16);
$item->addToServer();
```
Any item creations must be called in the method ```PluginBase::onLoad()``` to be saved in the API cache.