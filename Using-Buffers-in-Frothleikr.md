## Using Buffers ##

Buffers are a common concept in handling data. In Frothleikr, the buffer is simply a structure that keeps in memory an array of bytes of serialized data. This structure is provided for your use. Technically you can use Frothleikr without `struct ftr_io_buffer`, although you'll likely have no reason not to. 

Let's think back to how Frothleikr serializes its primitives. The generic pattern is

    ftr_breakxxe(value, broke_typexx);

The broke types in Frothleikr are simple wrappers around a small array of bytes representing the serialized data. Naturally, we can expect to need to serialize many pieces of data however. It's also only natural that it's nice to be able to group together our pieces of data in memory before we send them off to a target. This is what buffers are for in Frothleikr. 

Here's a simple sample of using `ftr_io_buffer`.

    struct ftr_io_buffer * buffer = ftr_create_buffer(0); // We pass 0 as the pre-alloc size
    ftr_write_u32(buffer, some_broke_u32,0); // Write some broke value to the buffer at index 0
    fwrite(buffer->data, buffer->size, 1, my_FILE_obj);
    ftr_free_buffer(buffer);

Let's analyze that.

On the first line, we create the buffer. The only argument you need to pass to `ftr_create_buffer` is the size the buffer should be pre-allocated at. When writing data to it, you never have to pre-allocate the buffer, as it will handle the realloc and append process for you. That doesn't mean you shouldn't pre-allocate however. If you're familiar at all with the STL in C++, you probably know that while `std::vector<T>` will expand for you,   it's a good idea to pre-allocate with it whenever you can. This is because expanding an array on the heap for every item you add is much less efficient than simply assigning those items. It's a similar idea with the buffer. Sure, the buffer will automatically expand for you with a call to realloc, but if you know ahead of time how big it's going to be, a pre-alloc will be more efficient. 

Next is the write function. There are of course many other write functions you can use to act on the buffer. These functions simply manage getting those serialized bytes into your buffer. If the bytes don't fit in the buffer, a reallocation occurs and they'll be placed in the new space. If they do fit in the buffer, the byte values will simply be assigned to where you specified to write them to. You've probably noticed that there's a third argument in the write function that we passed in as `0`. This is the position argument. The core read/write functions in Frothleikr do not seek or handle positioning for you. If you want this sort of functionality, you can use `ftr_io_buffer_seeker`, but we'll get into that another time.

Next as you probably already know, we saved the buffer to a file. As has been said before, Frothleikr does not make a point to handle file IO, network IO, etc. for you. It simply makes it easy for you to present it to these outlets. Despite not handling file IO, getting your serialized data into a file is possible with a simple call to `fwrite`. 

Once we've gotten our buffer sent off to whatever target we have, there's a possibility you'll want to get rid of it. `ftr_free_buffer` is that obvious solution. If you want to clear a buffers contents without actually destroying the buffer itself, you may use `ftr_clear_buffer(buffer);`  

That sums up buffers in Frotheleikr.