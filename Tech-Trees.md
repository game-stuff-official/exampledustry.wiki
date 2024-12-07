> [!Warning]
> Page under construction

The tech Tree is an integral part of any Mindustry mod. If you had strong turrets immediately then the game becomes too easy and is not fun anymore. Plus, the added sense of progression and gradual discovery keeps the player interested and engaged.

# Root
The root of a tech tree is the very first node. You begin with it unlocked and all other nodes connect to it in some way. In Mindustry and in most AEMs(Alternate Environment Mods) the root is the first stage of the core. On Serpulo it is Shard and on Erikeir its Bastion.

To set something to be the root of your tech tree you use the `research:` property.
```
name: Ormalute

research: {
  root: true
}
```
> [!Note]
> You may notice that your core's icon is missing its team color in the UI. If you know how to fix this please get in touch.
# Adding Nodes to the tech tree.

Adding nodes to the tech tree is easy.

Simply add the parent node to the `parent:` property of the `research` object.
```
name: Lead Conveyor

research: {
  parent: core-ormalute
}
```
# Objectives
Objectives are like secondary `parent:` nodes, except they are not connected. 

Use the `objectives:` array to add objectives.
```
name: Block

research:{
  parent: lead-conveyor
  objectives: [
    lead,
    copper
  ]
}
```