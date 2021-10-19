# World Orient on selected
For when you want a selected object to be oriented to the world

`cgmMeta.asMeta(sl=1)[0].p_orient = 0,0,0`

# Viewport Errors
```
import cgm
cgm.core.lib.mayaBeOdd_utils.killRoguePanel('DCF_updateViewportList')
```

# Node Networks Post builds
1) GROUP is your group. Put the geo in
2) ATTR is the name of the attr you want to be the enum switch
3) CONTROL is the name of the control you want the attr on
```
import cgm.core.classes.NodeFactory as NODEF
NODEF.build_conditionNetworkFromGroup(GROUP,ATTR,CONTROL)
```
it'll set up a vis driving network with that attr as the driver

# Create a group above the selected object or objects
```
for mObj in cgmMeta.asMeta(sl=1):
  mObj.doGroup(True,True,asMeta=True,typeModifier = 'Offset',setClass=True)
```

# Search and delete an attribute in the scene
```
for mObj in cgmMeta.asMeta(mc.ls()):
    if mObj.hasAttr('mirrorAxis'):
        print mObj
```
_Instead of print you would use `mc.delete mObj`_

# Animation Snippets
### Reset selected

### Reset All character controllers to bind pose

### FK/IK switch selected at current frame

### FK/IK switch selected all keys
