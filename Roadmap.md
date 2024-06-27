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
* **0.0-demo3** ([released 2024-03-10](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo3))
  * split items by those which can be blocks and those which are inventory-only
  * expand resource types and include them in default cuboid generation
* **0.0-demo4** ([released 2024-03-18](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo4))
  * falling debris items
  * flowing water
  * performance stress tests
* **0.0-demo5** ([released 2024-03-30](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo5))
  * lighting mechanic
  * farming
  * data-based item definitions and crafting
* **0.0-demo6** ([released 2024-04-14](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo6))
  * health
  * hunger
  * combat
* **0.0-demo7** ([released 2024-04-29](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo7))
  * tools (including bucket)
  * weapons and armour
  * mining speed
* **0.0-demo8** ([released 2024-06-04](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo8))
  * mobs (livestock and enemies)
* **0.0-demo9** ([released 2024-06-26](https://github.com/jmdisher/OctoberProject/releases/tag/v0.0-demo9))
  * logic powder
  * doors
  * automation
* **0.0-demo10**
  * swimming/drowning mechanic
* **1.0-pre0**
  * network optimization
* **1.0-pre1**
  * graphics replacement
* **1.0-rc1**
  * logic loop optimization


## Future ideas for post-1.0 release

* **electricity** - this was pushed out as it will do little to drive the actual design and implementation and can be added on top, as a feature.  This may change if it is determined to be a useful way of exposing possible design directions
* **riding entities** - there are still some open questions regarding how generalized to make this (for example, can multiple players be in the same *vehicle*?)
