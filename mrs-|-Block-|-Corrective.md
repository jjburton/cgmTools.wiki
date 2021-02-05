---

## Corrective WIP
```
blocks.simple.corrective
```

New block in progress for handling correctives setup

The simplest of corrective blocks will have the following data points we need to set:

- **``readerDriver``** | This is the handle that correlates to the joint these collective joints will follow.
- **``readerParent``** | This is the handle that we want our reader to follow. Most often this is the joint just above our readerDriver in the heirarchy.
- **``correctiveLayout``** | Each layout type will generate a set of joint/handles to be driven by subsequent sdks or other setups.
- **``readerKey``** | This let's us map a certain reader to a specific layout in case we have more than one. See types for more info
- **``readerKey``** | This

---

### Profiles

hinge

---

### Settings

---

#### correctiveLayout

`enum`. This is a master only setting. This is a very important setting. This is our puppet's offset value for all of it's rigBlock shapes. It is used at many points during rig creation. The main effect is how far off of the proxy surface your control shapes will cast themselves for this master block controls as well as all sub modules.

---

#### readerKey/readerType

`enum`. These are datLists that work together. A given reader may have more data points as we expand things.



---

#### Shared

See [shared settings](coreconcepts.html#shared-attributes)

- attachPoint
- attachIndex
- buildSDK
- jointRadius
- parentToDriver
- scaleSetup
- side
- visProximity, visLabels

---

### Define

Not a lot happening visually at this state for this block but it's important to watch your settings. 

----------
> ℹ️   | It is unnecessary to have a reader for each corrective block. Some may use the readers of another block. 
----------

---

### Form

---

### Prerig

---

### Rig


### RD
The first reader type RD was done by MRS pal Charles Wardlaw - the matrixAlign reader.
