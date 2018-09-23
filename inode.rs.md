## Understanding inode.rs

### DoubleEntryList

Conceptually, `double` represent indirect block pointers and mentally it looks like below

![inode pointer structure](https://upload.wikimedia.org/wikipedia/commons/a/a2/Ext2-inode.gif)

In the actual implementation, the `DoubleEntryList` structure looks like below:

![DoubleEntryList structure](https://github.com/xxks-kkk/RustFS-1/blob/master/img/inode.png)

As seen from the picture above, the indirect pointers are implemented as a 2D arrays (i.e., matrix): each row represents a block that an indirect pointer pointing to. Each column in the row represents a direct pointer that is contained in the block (i.e. row) that the indirect pointer pointing to.

### wirte function

To understand `write` function in `inode.rs`, consider the following example:

![write example](https://github.com/xxks-kkk/RustFS-1/blob/master/img/write.png)

Suppose `offset` is 21 and `data` is 7 KB long. Then `block_offset` is 1KB (21%4=1) and `start` is 5 (21/4=5). `blocks_to_act_on` represents the number of blocks we're going to work with. In our case the number is `2`. This makes sense: if we start to write 1KB away from the beginning of block 5 and we write 7KB, we can write until the end of block 6, which takes 2 blocks (block 5 and 6).

For the for loop, when `i` is 0, `num_bytes` is `PAGE_SIZE - block_offset`, which is 4-1=3. Then we fetch the page and write to it. When `i` is 1, `block_offset` becomes 0 (because for the rest of pages, we want to start to write from the
very beginning of the page). `num_bytes` is 7-3=4. After writing the data, we update the metadata of the inode and return the number of bytes we have written.