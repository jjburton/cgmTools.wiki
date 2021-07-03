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

keys | first keys are the driver attributes which are then broken down into dicts

Base dict
* d | driven attribute (can be nested)
* +d | the positive driver value
* -d | the negative driver value
* + | value on driven when driver value full
* – | value on driven when negative value full
* ease | dict | optional. Which will multiply driven value by this value based on the driven index. 0 being the first control for example
* skip | list | optional. Index of a part to skip for a specific attribute

Nested setups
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

# Notes
One simple thing we do in production is to keep notes per asset. There's often changes you make to an asset post build and it can be cumbersome trying to remember what all changes you made - added dynParent targets, changed a dynParent mode, mod rotate orders, rename something etc. Just a good practice.