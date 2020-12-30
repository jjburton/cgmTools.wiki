WIP

![](https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_ui_12282020.png)

# Overview


**mrsBuilder** is the UI for working with and creating Morpheus Rig System templates and rigs

**What can I do with it?**

Builder is where we build rigs with the Morpheus Rig System. We can
* Create Blocks
* Edit and wire Block structure
* Build puppet mesh
* Send rigs to build

The UI is divided into 2 parts
* **``Top Menu``** | This is where we do general contextual and utilities on our rig building
* **``Tabs``** | We currently have two tabs
  * **``Setup``** | This is our main rig building tab and had a few areas we'll look at
  * **``Utils``** | This builds from the cgmToolbox to have those tools easily ready

## Dependencies
* **``zooBaseMelUI``**
* **``cgm.core.mrs``**
* **``cgm.core``**

Some content is easier to put up on articles on CG Monastery so you'll find a lot more information there.

## Before you build

There's some important things to consider before pushing the build button- knowing which build method to use is also important.

1. Make sure all blocks are at **``skeleton``** state.
2. Run a precheck on all blocks. **``Block>Rig>Prechecks``** to look for bad settings that will make your build fail.
3. Only build in scene when you're messing around or troubleshooting. Otherwise use the Maya standalone method as it frees Maya and is actually faster.

## Accessing

1. UI | Top cgm menu - ``CGM> MRS > mrsBuilder``
2. Python

```python
import cgm
cgm.core.mrs.Builder.ui()
```
----------

## Concepts

A few important things going in:
* Rigblocks - see the section on them
* Context - general context info

### Context

This is an important concept with our system in general. In this case context means what blocks actions will happen to.

In the context section of the ui you can specify to main things:
* Start with
  * Selective
* Active

Context from there
* **``Self``** | just the block in context. Selected mode defaults to this
* **``Below``** | all blocks below
* **``Root``** | from the root block of the selected or active block below
* **``Scene``** | all blocks in scene

----------

***

# Top Menu

Those items along the top of the ui. Exciting!

----------
> ℹ️   | **Most menus can be torn off**
----------

## Options

* **``Profiles``** | Assign a particular build profile to the selected asset.For more information on the different block profiles, `see core concept <coreconcepts.html#build-profiles>`_.
* **``Dev Mode``** | Way for us to flag extra stuff when we're testing. Should be off for most users.
* **``Dock``** | Dock the ui to the side of the maya ui
* **``Reload``** | Reload and reopen the ui
* **``Reset``** | Reset ui

## Add Block
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_add.png" alt="drawing" align="right" width = 200>
The add block menu has a few points of interest

* Builds dynamically by walking our block modules to get blocks
* Then walks those blocks to find the profiles available per block

As we add more blocks we'll probably look at organization again. At one point we had an organic category but we don't really any rigBlocks other than organic right now so it didn't make sense.

* Clicking any of the profiles or rigBlocks will create a rigBlock using the settings specified
* **``Create Mode``** | The mode by which you want blocks created
    * **``Selection``** | First attempts to find a bounding box size by selected object(s)
    * **``Default``** | Use the modules's default size
* **``Rebuild``** | Rebuild the menu. Most often used during dev when we add new profiles or blocks.

## Select 
![](https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_newSelect_12102020.gif)

Rework of an old menu still in progress (Nov 2020). The purpose of this menu is for contextually selecting things. 

* **``Roots``** | ...
* **``Settings``** | ...
* **``Form | Orient Helper``** | ...
* **``Form | Handles``** | ...
* **``Form | Indice``** | Specific indice
* **``Prerig| Handles``** | ...
* **``Prerig| Indice``** | Specific indice
* **``Prerig| Joint Helpers``** | ...


----------
> ℹ️   | The old select menu or a semblance of it is accessible via the block list pop up.
----------

## Block
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_block.png" alt="drawing" align="right" width = 200>
This is your **main menu** for working with blocks when you're doing normal actions. When you're starting out you'll mainly be doing stuff here. **Remember, menus tear off.**

----------
### Form
* **``Snap to RP``** | Snap form handles to the rotate plane

----------
### Prerig
* **``Arrange | Cubic Even``** | Arrange prerig handles with a cubic curve evenly
* **``Arrange | Cubic Spaced``** | ... spaced to closest point on the cleaned curve
* **``Arrange | Linear Even``** | Arrange prerig handles with a linear curve evenly
* **``Arrange | Linear Spaced``** | ... spaced to closest point on the cleaned linear curve
* **``Handles | Lock``** | Lock the prerig handles in space so the template handles no longer affect
* **``Handles | Unlock``** | unlock the prerig handles in space so the template handles no longer affect
* **``Snap RP to Orient``** | Snap the RP define handle to the orient handle vector
* **``Snap to RP``** | Snap prerig handles to the rotate plane

* **``Visualize | RP Pos``** | Visualize the RP pos as the build understands it
* **``Visualize | Up Vector``** | Visualize the up vector as the build understands it

----------
### Skeleton
* **``Joints | get bind``** | Select the bind joints. Used for skinning work
* **``Joints | tag``** | Tag the skin joints with maya's tagging system

----------
### Rig
Calls for the rig state

* **``Prechecks``** | Run a block's prechecks before trying to rig to check for bad settings and head off issues.
* **``Proxy | Verify``** | Create proxy mesh for rigBlocks
* **``Proxy | Delete``** | Delete the proxy mesh
* **``Query Nodes``** | Query the rigNodes of the blocks. See the terminology section for more info 
* **``Reset Controls`` | Reset animation controls
* **``Rig Connect``** | Calls for connecting/disconnecting the bind skeleton to the rig skeleton
* **``Rig Disconnect``** | ...
* **``Step Build``** | See the ui documenation 

----------
### General
* **``Select``** | Select the roots
* **``Verify``** | Make sure the blocks are up to date
* **``Bake Scale``** | Bake the scale so that the blockScale is 1.0
* **``Duplicate``** | Duplicate the block
* **``Delete``** | Delete block
* 🆕 **``Outliner Color``** | Outliner color the blocks. Testing this one.

---------
### Mirror

MirrorBlocks 

* **``Build``** | Build mirrorBlocks
* **``Rebuild``** | Delete and rebuild the mirrorBlock
* **``Push``** | Push config to the mirrorBlock
* **``Pull``** | Pull...
* **``Self | Left``** | Some blocks have both left/right handles. This will push to the opposite side relative to the selected control
* **``Self | Right``** | ...pull
* **``Settings| Push``** | Push settings only
* **``Settings| Pull``** | Pull...
* **``SubShapes| Push``** | Push the shaper handles (cvs)
* **``SubShapes| Pull``** | Pull...


---------
### Blockdat
* **``Save``** | ...
* **``Load``** | ...
* **``Load State``** | ...
* **``Query``** | ...
* **``Copy``** | ...
**Specific**
* **``Define``** | ...
* **``Form``** | ...
* **``Prerig``** | ...
* **``Skeleton``** | ...

---------
### Form
* **``Block Mesh``** | Geo from the contexual blocks
* 🧪 **``Block Loft | Default``** | Lofted mesh from contextual blocks with channel history intact for custom needs
* 🧪 **``Block Loft | Even``** | ...

**Puppet Mesh**
We have a number of ways to get usable geo from our templates. For more information see the [Puppetmesh](https://www.cgmonastery.com/2018/12/puppetmesh/)

* **``Unified``** | Unified mesh generated
* **``Unified [Skinned]``** | .... skinned
* **``Parts Mesh``** | Segmented mesh
* **``Parts Mesh[Skinned]``** | ...skinned
* **``Parts Mesh[Parented]``** | ...parented

* **``Delete``** | ...

---------
### Names
* **``Name | Set tag``** | Sets the name tag of the rigBlock and renames dags as appropriate.
* **``Position| Set tag``** | Set the position name tag for the rigBlock
* **``nameList| edit``** | Brings up an edit ui. See fig below.
* **``nameList| iter baseName``** | Set the nameList of the rigBlock from the name. For example if the name is 'index', it would fill the nameList with that such ['index_1','index_2'...].
* **``nameList| reset``** | Reset the nameList to the data found either in the blockProfile dict or the base blockModule defaults.

**Edit nameList**

We use nameLists to store and call the important strings for our builds. They are datList attribute setups which is a custom thing we do with series of attributes. More on that another time.

* **``OK``**** | use what's typed in
* **``Use Profile``** | Use the profile list shown in the ui if there is one detected
* **``Iter Entry``** | Similar to iter above but iter a single string in the field
* **``Iter cgmName``** | Iter the name tag like above
* **``Cancel``** | don't do anything.

---------
### Parent
* **``Clear``** | ...
* **``To Active``** |  Set active rigblock as the blockParent of those rigblocks in context
* **``To Selected``** | Set parent to rigBlock found from maya selected block.

---------
### Set Position
Set the position tag
* **``none``** | Clear it
* **``...``** | read options...

---------
### Set Side
Set the side tag
* **``none``** | Clear it
* **``...``** | read options...

---------
### Siblings
* **``Form | Push Handles``** | Push form handles to siblings
* **``Form | Push sub Handles``** | Push form sub handles to siblings
* **``Prerig | Push Handles``** | Push prerig handles to siblings


----------
## Vis
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_vis.png" alt="drawing" align="right" width = 200>

This menu is for quickly accessing visibility functions to make working with blocks easier.

---------
### Focus
This is for focusing a the blocks in context by doing something to all the blocks _not_ in context.

* **``Clear``** | Clear the focus state so that everything is normal.
* **``Template``** | Maya template (wireframe)the blocks out of context 
* **``Vis``** | Hide the other blocks

---------
### Toggles
Some of these just toggle some attributes on the blocks in context

![FormMesh](https://www.cgmonastery.com/wp-content/uploads/2020/10/visFormMesh_v02.gif)

* **``Measure``** | Most blocks have measure nodes to see their distances for those inclined.
* **``RotatePlane``** | For blocks that have a rotatePlane visualization 
* **``Labels``** | Joint labels. You can turn them off when they get too busy.
* **``ProximityMode``** | Most blocks have the ability to turn off/on proximity mode to help keep things cleaner
:New * **``FormMesh``** | 
  * **``Reg``** | Normal mode
  * **``Template``** | Wireframe the form mesh for those blocks that have it
* **``Measure``** | Most 

**rigBlock, formNull, prerigNull**
* **``unlock``** | Visible, selectable
* **``lock``** | Visible, locked
* **``hide``** | Hidden
* **``show``** | ...

----------
## Advanced
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_advanced.png" alt="drawing" align="right" width = 200>

---------
### Names
* **``Name | Set tag``** | ...

----------
## Post
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_post.png" alt="drawing" align="right" width = 200>



