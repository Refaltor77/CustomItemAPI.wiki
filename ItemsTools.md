<h1 align="center">⛏️ Creates a tool ⛏️</h1>
<h3>Let’s create our first pickaxe ! 🎊</h3>

To create a pick in this example, it is as easy as creating a basic item<br>
Above all, you will need the use necessary to instantiate the object ```PickaxeItem```
```PHP
/* PickaxeItem */ use Refaltor\CustomItemAPI\Items\PickaxeItem;
/* AxeItem */ use Refaltor\CustomItemAPI\Items\AxeItem;
/* ShovelItem*/ use Refaltor\CustomItemAPI\Items\ShovelItem;
/* HoeItem*/ use Refaltor\CustomItemAPI\Items\HoeItem;
/* SwordItem*/ use Refaltor\CustomItemAPI\Items\SwordItem;
```

> It is important to know that for tools, the speed of blasting blocks, breaking blocks, particles and noise are managed directly in the API.<br>

To create our first pick we put the following code dans la méthode ```PluginBase::onLoad()```:

```PHP
$item = new PickaxeItem(new ItemIdentifier($id, $meta), $name, $tier, $mining_efficiency, $durability, $texture_path);
$item->addToServer();
```

Your pick is created! The operation for the other tools as well as the sword is the same thing.