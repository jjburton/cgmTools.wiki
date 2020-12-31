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
* 🆕 **``FormMesh``** | 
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

----------
> ⚠️    | Dev Only for now
----------

---------
### Define
* **``Load base size dat``** | Dev call for those making rigBlocks

---------
### Prerig
* **``Query Indices``** | Get's the indexes for the start/end handles as the system sees it. For Dev work.

---------
### Batch
These are general dev functions I don't know where else to put yet.

* **``Old Method``** | Snap handles to the block Frame
* **``Send File to Maya Py``** | Send a rig to build in maya stand alone so as not not take up your maya session.

---------
### Queries
These are for dev queries I'm not sure where else to put yet.

* **``Buildable?``** | Does the rigblock's module have all the information necessary to build its rig. Or at least the framework
* **``Visualize``** | Script editor representation of the hierarchy of the rigBlocks in the current context
* **``blockProfile Valid``** | Check to see if the blockProfile of blocks are still valid

---------
### Utilities
These are general dev functions I don't know where else to put yet.

* **``Block Current?``** | Snap handles to the block Frame
* **``Block Rebuild``** | Rebuilds a block. Takes it back to define state, wipes most attributes and rebuilds with the blockDat 
* **``Block Update``** | Probalbly depreciating this. Older version of Rebuild 
* **``Joint Labels | wire``** | Dev call to rewire old blocks without having to rebuild them 
* **``Reorder UD``** | Reorders the userDefined attributes alphabetically 
* **``Root Shape | Update``** | Remakes the root shape size and form
* **``Verify``** | Widely used call that's in the main utilities section for other users 
* **``blockModule | debug``** | Turn debug on for the blockModules in context 
* **``blockModule | info``** | Turn info on for the blockModules in context 
* **``blockProfile | update``** | Check the blockProfile setting against the registered options 

* **``Shape To``** | shape handles to the block Frame

---------
### AttrMask
:war Deprecated

----------
## Post
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_post.png" alt="drawing" align="right" width = 200>

----------
> ℹ️   | Rig Prep has mainly been replaced now by the send to mayapy functionality
----------

Generally speaking these things are for after you've completed a rig build. For full breakdown on post processes, look at the `core concepts post on it  <https://www.cgmonastery.com/2018/12/post-processes/>`_ .

* **``Rig Prep``** | Open a new ui to do rig cleaning functions. See `section below <#rig-prep>`_.
* **``Gather Blocks``** | Collect our rigBlocks to a group
* **``Up to Date?``** | Check our rigged blocks against module version
* **``Calls``** | Sub menu for calls we pushed to the Rig Prep
  * **``Gather Space Drivers``** | Collect dynParent world space drivers
  * **``Qss -Bake set``** | makes a bake set (currently targeting Unity workflow)
  * **``Qss - Delete set``** | Same but for deleting stuff
  * **``Qss - Export Set``** | Implemented in Dec 2018. This attempts to gather geo and joints in an export set
  * **``Is Historically Interesting``** | Something we're trying out. [See Post process](https://www.cgmonastery.com/2018/12/post-processes/) .
  * **``Controllers | Verify``** | Wire pick walking (requires Maya 2018)
  * **``Controllers | Purge``** | Remove pickwalking


* **``Puppet Mesh``** | [See Post process](https://www.cgmonastery.com/2018/12/post-processes/) .

----------------
# Setup Tab

The setup tab is divided into three main parts.

* **BlockList** | This is the black window on the left where we can select blocks to work with and access popup menus
* **Push/Context** | This The section on the top of the right that has the colored state change buttons
* **Active block editor** | This section gives us access to necessary block settings of the active block

----------------
## BlockList
<img src="http://mrsdocs.cgmonastery.com/_images/mrsBuilder_rigblock_list.png" alt="drawing" align="right" width = 200>

This ui element is a scroll list for selecting rigBlocks and access some other functions.

You can multi select this list | right click multi selection isn't currently done
Right click menu is only built when a single rigBlock is selected

The format is as follows: blocknameBlocktype - ``STATE``. If there is a side it will be appended to the front as R - blocknameBlocktype - ``STATE``. The ticks in front are to denote depth in a limited format we have with scroll lists in the ui.

I mess with this every now and then trying to find the best way to display the most info in the space and limitations for the format. Open to suggestion.

* ``Block Filter`` | Type to look for specific blocks. String search.

![](http://mrsdocs.cgmonastery.com/_images/blockFilter.gif)

* ``Refresh`` | Refreshes the list if you've been messing with stuff manually or if you've reopened your file or opened a new one.

---------------------
### Right Click Menu
<img src="http://mrsdocs.cgmonastery.com/_images/mrsBuilder_rightClick_single.png" alt="drawing" align="right" width = 200>

Only built when a rigBlock(s) is/are selected.

----------
> ℹ️   | **Doubleclick** | When you do this it makes that block the active block which loads the block editor on the right
----------

* **``Edit rollCount``** | Edit the roll count via a new pop up ui
* **``To active``** | Set the selected to the active rigBlock
* **``Select``** | Select the rigBlock
* **``Parent``** |
    * **``To Selected``** | Set the viewport selected rigBlock
    * **``To Active``** | Set the active rigBlock as the blockParent
    * **``Clear``** | Clear the blockParent
* **``Mirror``** |
    * **``Verify``** | Verify the rigBlock has a blockMirror
    * **``Rebuild``** | Rebuild the blockMirror
    * **``Push``** | Push blockDat to the blockMirror
    * **``Pull``** | Pull blockDat from the blockMirror
* **``Size``** | IN TESTING
* **``Set Name``** | Set the name tag of the rigBlock by uiPrompt
* **``Edit NameList``** | Edit the nameList of the rigBlock by uiPrompt

* **``Recolor``** | Recolor the rigBlock
* **``Verify``** | Verify the rigBlock
* **``Delete``** | Delete the rigBlock
* **``Duplicate``** | Duplicate the rigBlock

* **``To ScriptEditor``** | Send the block to the script editor as ``mBlock``
* **``To ScriptEditor as RigFac``** | Send the block to the script editor in a RigBlocks.rigFactory as ``mRigFac``
* **``Step Build``** | See `the ui documenation <#step-build>`_

----------
> ℹ️   | Single select pop ups have more options than multi. Many block types have custom pop ups when selected.
----------

----------------
## Push/Context
Section for setting context settings and pushing states. It has two main parts - context and state pushing

### Context

Set the context with three options currently.

![ContextUI](https://www.cgmonastery.com/wp-content/uploads/2020/10/builderUI_context_02272019.png)

<img src="https://www.cgmonastery.com/wp-content/uploads/2020/10/builderUI_context_02272019.pn" alt="drawing" align="center" width = 350>

  
**First is the main context:**

* **``self``** | just the main rigblock
* **``below``** | From the beginning
* **``root``** | From the top most blockParent of the current context and below
* 🧪 **``scene``** | All blocks. Don't use this for now. IN TESTING

**Begin actions with:**

* **``active``** | Start with the active block
* **``selected``** | Start with selected

**Force**

* **``False``** | If the block is at the current state, let it be. Except in self mode.
* **``True``** | Force means that even in the current state, it will rebuild that state. Normally you'll want this to be False

----------
> ℹ️   | **Self mode will push force to True.** 
----------

----------

State Pushing
----------------

.. figure::  _static/img/builder/builderUI_cpush_02272019.png
    :width: 350
    :align: center
    :figclass: align-center
    
Main buttons for changing rigBlock states. Works off of what you have in context.



---------
### Names
* **``Name | Set tag``** | ...

============
# Utils
See toolbox.
