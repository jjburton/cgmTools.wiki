There's often Post Build Processes we do to final a build.

There’s a lot of things we might do after a build.

* SDKs | Some setups we want to add sdks to after build
* Toon Stuff | there are are a number of toon face issues that I’ve not fully resolved on the build.

# SDKS

## Hands
For our first example. We’ll talk hands

![](http://www.cgmonastery.com/wp-content/uploads/2020/10/sdk_02.gif)

```python
import cgm.core.mrs.lib.post_utils as MRSPOST
reload(MRSPOST)
d_attrs = {'twist':{'d':'rz', '+d':10.0, '-d':-10.0, '+':30, '-':-30, 'ease':{0:.25, 1:.5}},
           'side':{'d':'ry', '+d':10.0, '-d':-10.0, '+':25, '-':-25,'ease':{0:.25, 1:.5}},
           'roll':{0:{0:{'d':'rx', '+d':10.0, '-d':-10.0, '+':10, '-':-40}},
           'd':'rx', '+d':10.0, '-d':-10.0, '+':80, '-':-40},
           'spread':{'d':'ry','+d':10.0, '-d':-10.0,'+':1,'-':-1,
           0:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':-40, '-':25}},#thumb
           1:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':-10, '-':25}},#index
           2:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':-5, '-':1}},#middle
           3:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':5, '-':-10}},#ring
           4:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':10, '-':-30}}}}#pinky
ml = cgmMeta.asMeta(sl=1)
MRSPOST.SDK_wip(ml,d_attrs=d_attrs)
```

1. Build rig WITH rigBlocks
1. Select right side finger parts nodes in order: thumb, index, middle, ring, pinky. If you have more or less fingers, it’s fine. Thumb just need to be 0.
1. Instance list
1. Run Script
1. Repeat for other hands in scene

Let’s talk through the code definitions with some more recent setups.

```python
d_fingersFlat = {'twist':{'d':'rz', '+d':10.0, '-d':-10.0, '+':30, '-':-30, 'ease':{0:.25, 1:.5}},
             'side':{'d':'ry', '+d':10.0, '-d':-10.0, '+':25, '-':-25,'ease':{0:.5, 1:.7}},
             'roll':{
                 0:{0:{'d':'rx', '+d':10.0, '-d':-10.0, '+':10, '-':-40}},
                 'd':'rx', '+d':10.0, '-d':-10.0, '+':90, '-':-40},
             'spread':{'d':'ry','+d':10.0, '-d':-10.0,'+':1,'-':-1,
             0:{0:{'d':{'ry':{'+':-11.9, '-':21},
                        'rz':{'+':-11},
                        'rx':{'+':35, '-':-38}},
                        '+d':10.0, '-d':-10.0}},#thumb
             1:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':-10, '-':25}},#index
             2:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':-5, '-':1}},#middle
             3:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':5, '-':-10}},#ring
             4:{0:{'d':'ry', '+d':10.0, '-d':-10.0, '+':10, '-':-30}}}}#pinky
```

**Keys**
first keys are the driver attributes which are then broken down into dicts

**Base dict**
* d | driven attribute (can be nested)
* +d | the positive driver value
* -d | the negative driver value
* + | value on driven when driver value full
* – | value on driven when negative value full
* ease | dict | optional. Which will multiply driven value by this value based on the driven index. 0 being the first control for example
* skip | list | optional. Index of a part to skip for a specific attribute

**Nested setups**
* d : {} | You can have multiple driven attributes on a driver with this
* index keys | the dict is checked for index keys which connect to the index of the module in the list of parts
* indexed sub key | ONLY do it on the given attribute

![](http://www.cgmonastery.com/wp-content/uploads/2020/10/woodyHand.gif)

I’m working through a series of presets that you can take and customize for your setups. I have the following I’m working through.

* d_fingers | base male/female
* d_fingers_flat | for woody here
* d_fingersPaw | animals with thumb. Done on frog
* d_pawFront | animals with simple two joint toes. Did with rabbit
* d_pawBack | ”’ but back
* d_talons | owl
* d_dragon| done on dragon initially for an animation test

# Toon
Been doing a good bit of toony work with Unity and here's some of what works there:

* Getting full squash and stretch working properly works best when all joints are just parented under the root on the same level. Experimented with segmentScaleCompensate and several setups and this is just the best looking result we could find.
* Parenting the module deform dags under the cog will let you use the cog as better scale root at present
* SEGMENT heads work really well. With the hip base setup you can get kinda the lower half rotating differently from the top. Done blendshape and joint based faces on top of this and works great. When I do this setup for a head I add an arrow shape to the root of the head segment for easier selection and change the dynParent setup to follow rather than space so that it can orient to the cog, puppet, world, etc.
* You'll want to make most of the anim scale settings attributes keyable 


Playing with this till I figure out what I want to do in the base setup.

Snip for hooking up a driven scale we want
```python
for mObj in cgmMeta.asMeta(mc.ls(type='joint')):
    if mObj.mNode.endswith('segJnt'):
        if not mObj.isAttrConnected('sz'):
                mObj.doConnectOut('sx','sz')
```

# Adding Controls
Sometimes you want to add a control to an existing setup and don't want to use a mrs block but want it to work with the other MRS tools. Here's the current implementation.

- Tag controls
- Add controls
- Reverify mirror setup

Tagging involves either tagging a right to left control or just a control. These calls do a couple of things:
- Tags these as cgmControl objects and verifies mirror ability (which adds red9 attributes)
- Mirror tagging sets up a message connection of the mirror controls one to another for a later mirror verification process to pick up

Adding controls involves adding these controls to whatever module you want to see these as their own. With facial joysticks I usually do it to the head or the muzzle depending on my setup.
- Whichever block you want to use, right click in the block list of Builder and `To ScriptEditor`. This will initialize it in local maya as mBlock
- Initialize the actual rig module via the code below
- Use the mModule control_add chunk below to add that control to the wiring of the module

Mirror verify
This is a very important step. It forces the puppet to reverify all the mirror structure which will pick up our new controls and make sure they're wired properly. You can find this is Post>Calls>Mirror Verify. You may want to redo the controller tagging as well but I'm not set on that one yet personally. It would depend on what kind of extra control it is.

```python
import cgm.core.mrs.lib.face_utils as FACEUTILS
reload(FACEUTILS)
FACEUTILS.controls_wireRightToLeft()#...this is a from to selection when you want mirroring of two face joysticks for example
FACEUTILS.controls_verifyAsControls()#...just regular control verification

mModule = mBlock.moduleTarget
reload(mModule.UTILS)
mModule.atUtils('controls_get')

mModule.atUtils('control_add')
```


# Notes
One simple thing we do in production is to keep notes per asset. There's often changes you make to an asset post build and it can be cumbersome trying to remember what all changes you made - added dynParent targets, changed a dynParent mode, mod rotate orders, rename something etc. Just a good practice.