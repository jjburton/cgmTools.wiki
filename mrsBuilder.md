WIP

# Overview

![](http://mrsdocs.cgmonastery.com/_images/ui_04302019.PNG)

**mrsBuilder** is the UI for working with and creating Morpheus Rig System templates and rigs

**What can I do with it?**

* Create rigBlocks
* Connect, change options and more
* Mirror blocks
* Post Processes

**Tool specs**
* Python
* Built on zooBaseMelUI

Some content is easier to put up on articles on CG Monastery so you'll find a lot more information there.

## Prebuild Notes

There's some important things to consider before pushing the build button- knowing which build method to use is also important.

1. Make sure all blocks are at ``skeleton`` state.
2. Run a precheck on all blocks. ``Block>Rig>Prechecks`` to look for bad settings that will make your build fail.
3. Only build in scene when you're messing around or troubleshooting. Otherwise use the Maya standalone method as it frees Maya and is actually faster.

### Accessing

1. UI | Top cgm menu - ``CGM> MRS > mrsBuilder``
2. Python

```python
import cgm
cgm.core.mrs.Builder.ui()
```

***

# Top Menu

Those items along the top of the ui. Exciting!

----------
> ℹ️  **_Tip:_** 
* multiselect works
* Most Menus can be torn off 
----------

ℹ️: | * multiselect works
* Most Menus can be torn off 
:---: | :---

## Options

* ``Profiles`` | Assign a particular build profile to the selected asset.For more information on the different block profiles, `see core concept <coreconcepts.html#build-profiles>`_.
* ``Dev Mode`` | Way for us to flag extra stuff when we're testing. Should be off for most users.
* ``Dock`` | Dock the ui to the side of the maya ui
* ``Reload`` | Reload and reopen the ui
* ``Reset`` | Reset ui
