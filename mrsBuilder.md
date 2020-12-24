# Overview

![](http://mrsdocs.cgmonastery.com/_images/ui_04302019.PNG)

**mrsBuilder ** is the UI for working with and creating Morpheus Rig System templates and rigs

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

#. Make sure all blocks are at ``skeleton`` state.
#. Run a precheck on all blocks. ``Block>Rig>Prechecks`` to look for bad settings that will make your build fail.
#. Only build in scene when you're messing around or troubleshooting. Otherwise use the maya standalone method as it frees maya and is actually faster.

### Accessing

#. UI | Top cgm menu - ``CGM> MRS > mrsBuilder``
#. Python

```python
import cgm
cgm.core.mrs.Builder.ui()
```

***
