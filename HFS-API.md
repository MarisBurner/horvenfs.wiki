The HFS API can be access after requiring the library as follows:
```lua
local hfs = require "hfs"
```

# Basic Functions

### hfs.buildPartition(pdir, name)

**parameters**
1. pdir : *string* The path for where you will create the HFS partition directory
2. name : *string* The meta name which the partition will default to when mounted

**throws**
- If the path already has an existing file/directory
---

### hfs.mountPartition(pdir[, name])

**parameters**
1. pdir : *string* The path of the HFS partition directory
2. name : *string* The name you choose to use for the partition (defaults to meta name)

**returns**
1. *string* The name the partition is mounted to

**throws**
- If the directory isn't detected to be an HFS directory
- If passed name is already used (If the partition has the same default name as another one, it just adds a number to it)
---

### hfs.unmount(name)

**parameters**
1. name : *string* The name of the partition
---

### hfs.isHFS(pdir)

**parameters**
1. pdir : *string* The path of the directory being checked

**returns**
1. *boolean* Whether or not the directory is an HFS partition 
---

### hfs.getHFSMeta(pdir)

**parameters**
1. pdir : *string* The path of the HFS partition directory

**returns**
1. *table* The metadata of the partition

What's usually included in the HFS Metadata:

| key | info |
| --- | --- |
| vers | The version number of the HFS that built the partition |
| name | The meta name of the partition |
---

# FS Functions