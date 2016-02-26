Here we will learn about the most basic part of how Frothleikr works to help you serialize data.

To begin with, Frothleikr will take primitive types and do these simple things.

- 1.) Serialize them in an endian safe manner. Most machines commonly used today are little endian, big endian is still very much a part of our lives however. Also, sometimes we want to ensure a certain type of endianness when serializing our data regardless of the endianness of the host. Frothleikr only requires you to be consistent about your endianness. If you serialize some data in big endian order, you must deserialize in big endian order. As long as you do that, endian issues will be no concern. 
- 2.) Arrange them in a byte per byte manner, base on defined endianness and size. 
- 3.) Make certain that your data is written at the size you expect. Typical variable types aren't always the same size in bytes. With Frothleikr, data types are presented very explicitly, and handled strictly according to the type. Types such as `typedef uint32_t ftr_u32` are guaranteed to be 4 bytes. 

Understanding this, Frothleikr is built with the idea that serialization must be handled at the smaller fundamental details in order to serialize complex types. There are many excellent serialization libraries in the open source community. What Frothleikr aims to do differently however is give a very lightweight, direct level of control to the programmer as to how to serialize data. With this mentality in mind, Frothleikr expects you to be very explicit about what types you serialize.

Here are the fundamental types in Frothleikr.

- `ftr_u8 (byte)`
- `ftr_u16`
- `ftr_u32`
- `ftr_u64`

- `ftr_s8`
- `ftr_s16`
- `ftr_s32`
- `ftr_s64`

Frothleikr provides built in functionality to serialize these types in a portable binary manner. Frothleikr also supports serialized floating point (IEEE 754) values, which will be discussed later. 

Beyond this, Frothleikr expects you to define your own logic as to how complex types are serialized, even common complex types such as strings.

That's enough chatter for now, yes? What's the actual method for breaking these down? That's the keyword right there, break. 

    ftr_u16 my_u16 = 42; // Here's our 16 bit uint
    ftr_brokeu16 my_bu16; // Here's our "broke" 16 bit uint
    ftr_break_u16b(my_u16, &my_bu16); // Here we break the u16

You probably already have a good idea about what happened there. We declared our `ftr_u16`. Then we declared our "broke" type. Then, using `ftr_break_u16b' we broke down that u16 into a byte by byte sequence, in big endian byte order. 

That's all that is required to serialize a simple integer into a collection of bytes. However, obviously being able to get back at it is important.

    ftr_u16 u16 = 0;
    ftr_brokeu16 bu16;
    u16 = ftr_assemble_u16b(&bu16); 
    // Notice how we assemble from big endian
    // If we wrote "u16 = ftr_assemble_u16l(&bu16), the data would be interpreted wrong!

Nothing in these code samples invokes any memory allocation, so no memory cleanup is necessary.

Handling the serialization/deserialization of primitive types in Frothleikr is really quite simple. Sadly, serialization in any given program isn't likely to be this simple and small scale. As we go on, we'll see how Frothleikr makes it a bit simpler bringing together a method for serializing complex types. 