---
```
blocks.simple.corrective
```

[Tracking discucssion](https://github.com/jjburton/cgmTools/discussions/158)

New block in progress for handling correctives setup

The simplest of corrective blocks will have the following data points we need to set:

- **``readerDriver``** | This is the handle that correlates to the joint these collective joints will follow.
- **``readerParent``** | This is the handle that we want our reader to follow. Most often this is the joint just above our readerDriver in the heirarchy.
- **``correctiveLayout``** | Each layout type will generate a set of joint/handles to be driven by subsequent sdks or other setups.
- **``readerKey``** | This let's us map a certain reader to a specific layout in case we have more than one. See types for more info
- **``readerType``** | The kind of reader this index will use


----------
> ℹ️   | It is unnecessary to have a reader for each corrective block. Some may use the readers of another block. 
----------

---

# Profiles

hinge

---

# Settings

---

## correctiveLayout

`enum`. A given layout will generate a set of handles. You can have multiple layouts per block.

- **``single``** | Positive and negative axis up on the given handle. y+ and y- most typically
- **``both``** | Positive and negative axis out on the given handle. x+ and x- most typically
- **``hipRight``** | planned
- **``hipLeft``** | planned
- **``shoulderRight``** | planned
- **``shoulderLeft``** | planned

---
## correctiveDirection

`enum`. what direction for the layout..

- **``up``** | 
- **``down``** | 
- **``outPos``** | 
- **``outNeg``** | 
- **``forward``** | 
- **``back``** | 

---
## correctiveSetup

`enum`. How to setup the layout

- **``default``** | Most typically for special layouts
- **``simpleBlend``** | half the rotation of the given axis
- **``rollBulge``** | 
- **``midBulge``** | 
- **``slideWidth``** | 
- **``calf``** | 

---

## readerKey/readerType

`enum`. These are datLists that work together. A given reader may have more data points as we expand things.

**Plugs**
On assumed zyx orient. In/out language to make mirror setups clearer.

- **``fwdPos``** | x+
- **``fwdNeg``** | x-
- **``sideIn``** | y+
- **``sideOut``** | y-
- **``twistIn``** | z+
- **``twistOut``** | z-

**Reader Types**

- **``none``** | no reader
- **``alignMatrix``** | base/target setup where when the joint aligns to the target matrix we get a 1.0 value.

---

## Shared

See [shared settings](Core-Concepts#shared-attributes)

- attachPoint
- attachIndex
- buildSDK
- jointRadius
- parentToDriver
- scaleSetup
- side
- visProximity, visLabels

---

# Define

Not a lot happening visually at this state for this block but it's important to watch your settings. 



---

# Form

---

# Prerig

---

# Rig


### RD
The first reader type RD was done by MRS pal Charles Wardlaw - the matrixAlign reader.
