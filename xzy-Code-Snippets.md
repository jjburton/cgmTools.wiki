# World Orient on selected
For when you want a selected object to be oriented to the world

`cgmMeta.asMeta(sl=1)[0].p_orient = 0,0,0`

# Viewport Errors
```
import cgm
cgm.core.lib.mayaBeOdd_utils.killRoguePanel('DCF_updateViewportList')
```

# Create a group above the selected object or objects
```
for mObj in cgmMeta.asMeta(sl=1):
  mObj.doGroup(True,True,asMeta=True,typeModifier = 'Offset',setClass=True)
```

# Animation Snippets
### Reset selected

### Reset All character controllers to bind pose

### FK/IK switch selected at current frame

### FK/IK switch selected all keys
