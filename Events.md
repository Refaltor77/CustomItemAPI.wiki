<h1 align="center">⚡ Events of items ⚡</h1>

<h3>In CustomItemAPI, when creating an item you have the possibility of code for certain events. 😆</h3>

Here are all the events available by type of items:
```YAML
BasicItem:
   - onInteract
   - onDestroyBlock
   - onClickAir
   - onAttackEntity

ArmorItem:
   - onInteract
   - onDestroyBlock
   - onClickAir
   - onAttackEntity

PickaxeItem: # ShovelItem, SwordItem, AxeItem, HoeItem
   - onInteract
   - onDestroyBlock
   - onClickAir
   - onAttackEntity
   - onBroken

FoodItem: 
   - onInteract
   - onDestroyBlock
   - onClickAir
   - onAttackEntity
   - onConsume
```

<h3>Each event has its parameters which are mandatory to cause no error ! ⛔</h3>

```onInteract``` -> ```Player $player, Block $blockReplace, Block $blockClicked, int $face, Vector3 $clickVector, Item $item```<br>
```onDestroyBlock``` -> ```Block $block, Item $item```<br>
```onClickAir``` -> ```Player $player, Vector3 $directionVector, Item $item```<br>
```onAttackEntity``` -> ```Entity $victim, Item $item```<br>
```onConsume``` -> ```Living $consumer, Item $item```<br>
```onBroken``` -> ```Item $item```<br>