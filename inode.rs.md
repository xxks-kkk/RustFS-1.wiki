## Understanding inode.rs

### DoubleEntryList

Conceptually, `double` represent indirect block pointers and mentally it looks like below

![inode pointer structure](https://upload.wikimedia.org/wikipedia/commons/a/a2/Ext2-inode.gif)

In the actual implementation, the `DoubleEntryList` structure looks like below:

![DoubleEntryList structure](https://github.com/xxks-kkk/RustFS-1/blob/master/img/inode.png)

As seen from the picture above, the indirect pointers are implemented as a 2D arrays (i.e., matrix): each row represents a block that an indirect pointer pointing to. Each column in the row represents a direct pointer that is contained in the block (i.e. row) that the indirect pointer pointing to.