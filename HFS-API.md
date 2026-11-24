The HVFS API can be access after requiring the library as follows:
```lua
local hvfs = require "horvenfs"
```

# Basic Functions

### hvfs.buildPartition(pdir, name)

**parameters**
1. pdir : *string* The path for where you will create the HVFS partition directory
2. name : *string* The meta name which the partition will default to when mounted

**throws**
- If the path already has an existing file/directory
---

### hvfs.mountPartition(pdir[, name])

**parameters**
1. pdir : *string* The path of the HVFS partition directory
2. name : *string* The name you choose to use for the partition (defaults to meta name)

**returns**
1. *string* The name the partition is mounted to

**throws**
- If the directory isn't detected to be an HVFS directory
- If passed name is already used (If the partition has the same default name as another one, it just adds a number to it)
---

### hvfs.unmount(name)

**parameters**
1. name : *string* The name of the partition
---

### hvfs.isHVFS(pdir)

**parameters**
1. pdir : *string* The path of the directory being checked

**returns**
1. *boolean* Whether or not the directory is an HVFS partition 
---

### hvfs.getHVFSMeta(pdir)

**parameters**
1. pdir : *string* The path of the HVFS partition directory

**returns**
1. *table* The metadata of the partition

What's usually included in the HVFS Metadata:

| key | info |
| --- | --- |
| vers | The version number of the HVFS that built the partition |
| name | The meta name of the partition |
---

# FS Functions