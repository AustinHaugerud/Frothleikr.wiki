# Archives #

Frothleikr in truth only serializes basic primitive types. When it comes to complex types, the serialization process has to be user defined. Based on what we've learned so far, this would mean needing to wrap over Frothleikr in a sense. While there's more than one way to do this, an immediately thought of approach would likely resemble something like this. (Assuming you're writing your program in C and not C++)

    struct Vector2i { ftr_s32 x; ftr_s32 y; };

    void serialize_Vector2i(struct ftr_io_buffer * buffer, struct Vector2i * vec,ftr_u64 pos) {
        struct ftr_brokes32 bx, by;
        ftr_break_s32b(vec->x, &bx);
        ftr_break_s32b(vec->y, &by);
        ftr_write_s32(buffer, &bx, pos); ftr_write_s32(buffer, &by, pos + sizeof(ftr_s32));
    }

Something like this isn't necessarily too bad. In reality there isn't a way around having to write these kinds of functions. There is a way to expose your complex types more nicely to Frothleikr using archives however. 

Let's make it clear what archives are. Archives are simple structures that keep information about what needs serialized, and then how to go about it. That's it. You could say that it emulates OOP to an extent. When your archive is prepared and ready to deploy, you can send it along to `ftr_write`/`ftr_read` and let your work play out. 

There are 4 function pointers that an archive keeps concerning read/write. 

- `ftr_write`
- `ftr_read`
- `ftr_swrite`
- `ftr_sread`

An archive also keeps a void pointer to what it's archiving, called `parent`. 
- `void * parent;`

It's important to assign whatever structure you're serializing to this.

These function pointers are meant to be bound to your own implementations of them. 

    struct Vector2i { ftr_archive archive; /*...*/ };

    void serialize_Vector2i(struct ftr_io_buffer * buffer, void * vector, ftr_u64 pos) { /*...*/ }
    /*
     * Create your other serialization/deserialization functions
     */

    void init_Vector2i(struct Vector2i * vec) {
        vec->x = 0; vec->y = 0;
        vector->archive.parent = vector; 
        ftr_archive_bind_write(&vector->archive, &serialize_Vector2i);
        // Bind your other functions to the archive
    }
 
    // In some other part of your program you can now do this
    struct Vector2i my_vec; init_vector(&my_vec);
    ftr_write(some_buffer, &my_vec.archive, some_pos);

You can also create your behaviour of course for seek read/write functions with archives. Archives don't really lessen the amount of work you do defining serialization behaviour for complex types. They can however allow you to write more generic and simple code. Rather than having to expose different serialization functions all over the place, you can better manage them independently, and think less about it when using generic read/write sread/swrite functions. 

That sums up archives in Frothleikr. 