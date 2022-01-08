<h1 align="center">⛏️ Creates a tool ⛏️</h1>
<h3>Let’s create our first custom apple ! 🎊</h3>

To create a applein this example, it is as easy as creating a basic item<br>
Above all, you will need the use necessary to instantiate the object ```FoodItem```
```PHP
use Refaltor\CustomItemAPI\Items\FoodItem;
```

> It is important to note that the item consumption system is managed by the API directly.

To create our first custom apple we put the following code in the method ```PluginBase::onLoad()```:

```PHP
$item = new FoodItem(new ItemIdentifier($id, $meta), $name, /* int */$food_restore, /* float */$saturation_restore, $texture_path, $max_stack_size);
$item->addToServer();
```

Your custom apple is created !