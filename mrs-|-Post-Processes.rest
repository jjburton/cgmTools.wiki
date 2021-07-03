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




# Notes
One simple thing we do in production is to keep notes per asset. There's often changes you make to an asset post build and it can be cumbersome trying to remember what all changes you made - added dynParent targets, changed a dynParent mode, mod rotate orders, rename something etc. Just a good practice.