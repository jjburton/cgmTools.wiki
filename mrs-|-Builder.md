![](https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_ui_12302020.png)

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

Generally speaking these things are for after you've completed a rig build.

* **``Rig Prep``** | Open a new ui to do rig cleaning functions. See `section below <#rig-prep>`_.
* 🧪 **``Report``** | First pass on post rig report. Walks nodes to figure out joint counts and much much more.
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

![ContextUI](http://mrsdocs.cgmonastery.com/_images/builderUI_context_02272019.png)

  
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

###State Pushing
![State Pushing](http://mrsdocs.cgmonastery.com/_images/builderUI_cpush_02272019.png)
    
Main buttons for changing rigBlock states. Works off of what you have in context.

----------------
## Active Block

![Active Block UI](https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_menu_12292020_activeBlock.png)

----------------
### Display
The top is the active block display.

* **``...``** | String of the active block
* **``<<``** | You can load the current block from the block list with the **``<<``** 
* **``Clear``** | Clear the active block

----------------
### :new Block Editor

The block editor is a way to organize the huge list of settings that can affect our block. This replaces the older attrMask tech attempt which though better still didn't let us access all attribute types. Strings for example can't be viewed in the channelbox list. So, this was our answer.

You'll find every settings we want you touching broken down in sections by what section most connects to that setting. They are color coded to our state colors as well.

----------------
# Special UIs

## 🆕  To Maya Standalone
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_ui_12302020_toMayaPy.png" alt="drawing" align="right" width = 200>

We don't really build in maya live anymore unless testing things. It's generally a much better workflow to prep something and send it to build rather than wait for live maya to build. That's what this ui is for. It's accessed via **``Top Menu>Advanced>Batch>To Maya Stand Alone``**

This a way to toggle what post processes you want run on a build and send it off to build. You check what you want and then press build. If all is well a maya stand alone window will open and you're off to the races.

**Recommended**
* **``Mirror Verify``** | Setup mirror wiring and functions on a puppet
* **``Connect Rig``** | Connect the bind skeletons to the rig drivers
* **``Controller Verify``** | Wire for proximity vis and pick walking (2018+)
* **``Add Qss Sets``** | Setup standard qss sets

**Cleanup**
* **``Gather Space Drivers``** | Collect dynParent world space drivers
* **``Gather Blocks``** | Gather blocks to a blocks group
* **``Parent Block Group``** | Parent rig block group to the rig null
* **``Gather World Dags``** | Gather all the extra stuff parented to the world to a group for easy clean up
* **``Hide Joint Axis``** | Hide all the joint's axis handles in scene
* **``Hide Vis Sub``** | Hide vis sub controls on all modules

**Experimental**
* **``IHI``** | Is Historically Interesting. Something we're trying out. See [Post Processes](https://www.cgmonastery.com/2018/12/post-processes/)
:test * **``Blocks delete``** | Not functioning yet

**Mesh**
* **``Puppet Mesh``** | Build puppet mesh
* **``Proxy Mesh``** | Verify proxy mesh setups per module

**Delete**
* **``Unused Shaders``** | Get rid of any extra shaders that aren't connected to anything
* **``Unused Layers``** | Lose empty layers
* **``Remove References``** | Get rid of references you might have used for aids for building
* **``Delete cgmLightGroup``** | Lose the cgmLightGroup if you have one

----------------
## 🆕 | 🧪 Block Picker
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_ui_12302020_picker.png" alt="drawing" align="center" width = 200>

First pass on a picker for blocks repurposed from our block editor r&d. It builds by states. This is very much in progress and will continue to evolve.

----------------
## Step Build
<img src="https://www.cgmonastery.com/wp-content/uploads/2020/12/builder_ui_12302020_stepBuild.png" alt="drawing" align="right" width = 200>

Previously we had to process a rig build manually step by step when we wanted to check things. This is a simple ui which populates the rig steps and let us easily step through and undo steps while we're mucking about fixing stuff.

 * **Header** | Name of the block loaded to the stepBuilder
 * **``Reload``** | Reloads the block module to pull in updates when we're testing
 * **``Log Self``** | Log the local data to the rigFactory.
 * **``INFO``** | Set the block module to info logging
 * **``DEBUG``** | ... enable debug mode. More Prints!
 * **Build Order** |  important note is that these options will change by block type as they use that blocks rig order steps. It just takes each step and puts it on a button
 * **Report** | Reports the last successful step in case you forget where you were testing things. Clicking it refreshes the data

----------
# Utils
See toolbox.

----------
# Updates

We try to keep this updated with big feature adds to see how it's changed over time.

----------
## 2020

### 2020.4
* **New Send to Maya Py UI** | New ui for this from the old no option method
* **Bone tagging** | added
* **Block Editor** | added. Replacing attrMask tech
* **Select menu** | Reworked
* **Picker** | First pass on picker using the old tech for the build on click menu
* **Pickwalking** | Should be on all blocks now
* **Vis Form Mesh** | Added calls and tech

### 2020.3
* **Report** | First pass
* **Eye** | new clam lid
* **Face blocks** | Interactive handle sizing
* **Proxy Module Vis** | added feature and wiring

### Spring/Summer

* **Maya py** | Implemented ability to build rigs via maya stand alone so as to not take control of your maya instance
* **Prechecks** | Implemented prechecks to the batch build and menu
* **Siblings** | Initial functionality for block siblings
* **Vis Menu** | Added vis menu

----------
## 2019

### April
* **Select Menu** | First pass 
* **Relayout** | Split the top contextual menu to 3 - Block, Vis, Advanced. Focused on simplification
* **Dev mode** | First implementation currently only affects attrMasking.
* **AttrMasking** | first pass
* **Filtering** | added block filtering search bar
* **Name Match** | added check for duplicate block naming dicts
* **Color Coding** | Block list colorized by block state
* **BlockList** | Rewrote the scroll list python object to get around maya being stupid
 
----------
### February
* Hit on ui updates in general
* Added new contextual menu options: Geo, mirror, blockFrame and new sub options
* **Step Build** | initial documentation
* Progress bar implemented
* Context menu | made frame element with a context report similar to the mrsAnimate time context stuff I'd been messing with
 
----------
### January

* Added Focus framework and functionality to UI
* Added new Post Process UI
* Added new RP Pos visualize button
* Did a pass on making contextual functions that I can not clear the block list
* Head | new right click menu
* New contextual rows
   * Name List
   * Reset to Profile
   * Iter from Base Name
* Side | duplicated from right click menu
 
----------
## 2018

### December

* Minor bug fixes for MRS Makers Workshop
* IsHistoricallyInteresting first pass
* Began documentation for the tool

----------

### October
* Major update with MRS workflow update
* Added multi select to the rigblock scroll list
* Added refresh button
* Added Utilities-Contextual
* Reworked Add menu

