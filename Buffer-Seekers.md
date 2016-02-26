## Buffer Seekers ##

As we previously learned, the core read/write functions in Frothleikr don't have any form of seeking, automatic position updating etc., whatever you wish to call it. While this may be useful for some people, it would be irritating if it was the only option. That is why `ftr_io_buffer_seeker` exists. Essentially, you'll still be using the `ftr_io_buffer` structure, but you're going to use the seeker with it. 

Let's make it clear what a seeker does. A seeker will let you take a buffer you've already created, and say "I want to start acting on this buffer with this behaviour." Every time you act on that buffer using the seeker, it'll update based on what you told it to do. 

Seekers keep in mind a small few things:

- IO mode - With a seeker you can say what kind operation is permitted. You can tell the seeker to only allow reading, or writing, or you can tell it to allow both. It's up to you.

- Direction - A seeker doesn't have to go forward, you can tell it to travel in reverse. 

- Seek base - You can specify whether the base seek position is relative to begin, or end. 

Here's how we could create a seeker and bind it to the buffer, set up for forward travel, starting at begin, for write-only operations.

    struct ftr_io_buffer * buffer = ftr_create_buffer(0);
    struct ftr_io_buffer_seeker seeker;
    ftr_init_seeker(buffer, &seeker, "w");

There you have it, your buffer is created and bound together with your seeker. Now how do we use the seeker? 

    ftr_swrite_<type>(&seeker, <type var>);

The naming convention for seeker read/write functions is the exact same as the core read/write functions, just remember that 's' before read/write. That's pretty simple eh? 

Now let's step back to `ftr_init_seeker`, because we need to cover the third argument. There's a good amount of potential modes you can assign to a seeker. Rather than require each one to be given separately in a length list of arguments, a c-string is parsed and the modes are determined from that. Here's some information on how to set those modes. 

### Modes ###

First the read and write flags. It's mandatory you specify these, as by default they're both disabled.

- r = read
- w = write

Now the direction flags. If not specified, the assumed direction is forward. You cannot use both modes.

- l = forward direction
- h = reverse direction

Now the base flags. The assumed base is begin. You cannot use both modes. 

- b = begin
- e = end

That sums up seekers in Frothleikr. 