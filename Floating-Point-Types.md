# Floating Point Types #

Handling serialization of floating point types very simple, it just requires an intermediate step. 

Frothleikr has no "broke" type for floating point types of data, only integers. How is serializing floating point data simple if Frothleikr doesn't even do it? Well, yes, Frothleikr doesn't serialize a float/double directly, but it will pack it into something it does. 

    ftr_u32 ftr_pack_float(float val);
    float ftr_unpack_float(ftr_u32 val);

    ftr_u64 ftr_pack_IEEE754(long double val, unsigned bits, unsigned expbits);
    long double ftr_unpack_IEEE754(ftr_u64 val, unsigned bits, unsigned expbits);

These are the basic functions for packing/unpacking floating point data in Frothleikr. Once your floating point value is packed in an integer, you can serialize it just like any other integer. 

`ftr_pack_float` is a quick simple approach. It does have some drawbacks. This function has the tendency to lose some precision, often times being very slightly different unpacked than the original value. The error can be expected to something such as 0.005f. If you're storing floats and are not too concerned about keeping dead accuracy, you may find this function suitable.

`ftr_pack_IEEE754` is the more heavyweight advanced function. To begin with, you don't have to use this function explicitly. You're provided with some macros to use this more easily. 

    ftr_pack_double_u32(val);
    ftr_pack_double_u64(val);

    ftr_unpack_double_u32(val);
    ftr_unpack_double_u64(val);

These packing/unpacking methods are much better at preserving the original value of the floating point value than `ftr_pack_float_u32`. Even if you pack your value in a u32 integer, the accuracy will most likely be dead on. You can also pack much larger and more precise floating point types.

That sums up serializing floating point types in Frothleikr. 