Here is a sketch of the rough project plan for OctoberProject (much of this also applies to [OctoberPlains](https://github.com/jmdisher/OctoberPlains)).

These plans should be considered subject to change as they are really just intended to demonstrate the priority and roll-out plan for features and mechanics.  A key distinction here is that **demo** releases are considered just "tech demos" and they will be _very rough_ to use.  **pre** is for pre-releases which are still subject to substantial changes but should be more generally considered "usable".  **rc** is for the release candidates, meaning that they will only see changes related to large bugs or performance problems, but not feature-level work.

* **0.0-demo0** (released 2024-02-06)
  * Initial demo
* **0.0-demo1** (released 2024-02-22)
  * infinite worlds ([68be64cc9de683f0f2f7ba3e1416651d23c58493](https://github.com/jmdisher/OctoberProject/commit/68be64cc9de683f0f2f7ba3e1416651d23c58493))
  * ~vector movement~ (removed as this doesn't solve an actual problem)
    * see https://github.com/jmdisher/OctoberProject/wiki/Design-question-%E2%80%90-Entity-movement-on-server#current-plan for updated plan
  * consequence update design ([ae3f66b31454fd334bd615bb78e3c36af59d8c5c](https://github.com/jmdisher/OctoberProject/commit/ae3f66b31454fd334bd615bb78e3c36af59d8c5c))
* **0.0-demo2** (released 2024-03-05)
  * crafting table
  * furnace
  * send "cancel" command from the client on escape
* **0.0-demo3**
  * split items by those which can be blocks and those which are inventory-only
  * electricity experiments
  * expand resource types and include them in default cuboid generation
* **0.0-demo4**
  * falling debris items
  * flowing water
  * performance stress tests
* **0.0-demo5**
  * lighting mechanic
  * farming
* **0.0-demo6**
  * health
  * hunger
  * combat
* **0.0-demo7**
  * tools (including bucket)
  * mining speed
  * electric tools
* **0.0-demo8**
  * logic powder
  * doors
  * automation
* **0.0-demo9**
  * armour
  * mobs
* **1.0-pre0**
  * network optimization
* **1.0-pre1**
  * graphics replacement
* **1.0-rc1**
  * logic loop optimization

Ideas being delayed until **1.1** development begins (after **1.0** is complete):
* riding entities
* declarative crafting mechanics