# Drawing and Display Streams

In _Build Your First Interactive Program,_ we learnt how to make our own windows.
In Medley, we can create _windows_ for drawing, similar to a pixel
art editor - a bitmap editor. A bitmap is a rectangular array of pixels.

The form `(BITMAPCREATE width height)` creates and returns a bitmap object,
but we cannot see it until we display it.  Let's assign the value to
a variable and call the _bitmap editor_ to view it. We can edit a bitmap using:

`(EDITBM bitmap)`

In an Exec, create a 40 x 40 bitmap and store it in the variable `my.bitmap`:

`(SETQ my.bitmap (BITMAPCREATE 40 40))`

and then open the bitmap editor:

`(EDITBM my.bitmap)`

<figure><img src=".gitbook/assets/image (2) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

Your cursor will now display the outline of the window you created. Your Prompt Window displays: _Indicate the position for the Bitmap Edit Window_. Left-click on an empty space in your workspace to place your bitmap editor.<br>

<figure><img src=".gitbook/assets/image (3) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

To draw, hold down on your left mouse button, and to erase, hold down your middle mouse button.

To save your bitmap, hold down the middle mouse button in the solid gray box in the upper-center area. A menu will appear. While holding down the middle mouse button, place your cursor on top of "OK" and let go. Your work will be saved, and the window will close. The next time you edit your bitmap, you'll see what you previously drew.

<figure><img src=".gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

Bit BLock Transfer or `BITBLT` is a method for displaying a bitmap inside another
bitmap or a window.

`BITBLT` accepts the following parameters:

`(BITBLT sourcebitmap sourceleft sourcebottom destinationbitmap destinationleft
destinationbottom width height sourcetype operation texture clippingregion)`

`sourcebitmap`: The bitmap to be moved into the destination bitmap

`sourceleft`: A number, starting at 0 for the left edge of the source bitmap,
that tells BITBLT where to start moving pixels from the sourcebitmap. For example,
to skip the leftmost 10 pixels of the source bitmap,
`sourceleft` should be 10. The default value is 0.

`sourcebottom`: A number, starting at 0 for the bottom edge of the source bitmap,
that tells `BITBLT` where to start moving pixels from the source bitmap.
For example, if the bottom 10 rows of pixels of the source bitmap are not to be moved,
`sourcebottom` should be 10. The default value is 0.

`destinationbitmap`: The bitmap that will receive the source bitmap.
This is often a window (actually the bitmap of a window, but Interlisp takes
care of that for you).

`destinationleft`: A number, starting at 0 for the left edge of the destination
bitmap, that tells `BITBLT` where to start placing pixels from the source bitmap.
For example, to place the source bitmap 10 pixels in from the left, `destinationleft`
should be 10. The default value is 0.

`destinationbottom`: A number, starting at 0 for the bottom edge of the destination
bitmap, that tells BITBLT where to start placing pixels from the source bitmap.
For example, to place the source bitmap 10 pixels up from the bottom,
`destinationbottom` should be 10. The default value is 0.

`width`: How many pixels in each row of the source bitmap to copy.
The same amount of space is used in the destination bitmap to receive the
source bitmap. If this argument is `NIL`, it defaults to the number of pixels
from `sourceleft` to the end of the row of the source bitmap.

`height`: How many rows of pixels of the source bitmap should be moved.
If this argument is `NIL`, it defaults to the number of rows from `sourcebottom` to
the top of the source bitmap.

`sourcetype`: Refers to one of three ways to convert the source bitmap for
writing. For now, just use ’INPUT.

`operation`: Refers to how the source bitmap gets BITBLT’d on to the destination bitmap. ’REPLACE will BLT the exact sourcebitmap. Other operations allow you to AND, OR or XOR the bits from the sourcebitmap onto the bits on the destinationbitmap.

`texture`: An integer considered as a pattern in combination with the source bitmap.
Just use `NIL` for now.

`clippingregion`: Just use NIL for now.

{% hint style="info" %}
Try displaying your new artwork in a new window. Refer to previous chapters if you need a refresher on windows.
{% endhint %}

***

We've learnt how to create windows with a predefined size, border, and title.
To keep things simple, we can do without those.

In an Exec, type `(SETQ my.window (CREATEW))`

Your cursor will change. You can now click, drag, and create a new window of any size.
The variable `my.window` will hold the value of the window object you create.

<figure><img src=".gitbook/assets/image (3) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

A window is a type of _display stream_. A display stream is an Interlisp object that
knows how to draw its contents.
We viewed our bitmap using the bitmap editor `EDITBM`.
Now let's write a little code to draw in the window we created.

There are many functions that draw to display streams; here are
five basic ones:

**BITBLT**: `(BITBLT sourcebitmap sourceleft sourcebottom destinationbitmap destinationleft
destinationbottom width height sourcetype operation texture clippingregion)`

As described above; you can use a window (e.g., `my.window`) as the `destinationbitmap`
parameter.

**DRAWLINE**: `(DRAWLINE x1 y1 x2 y2 width operation stream color dashing)`

Example: `(DRAWLINE 10 15 100 150 5 ’INVERT my.window)`

<figure><img src=".gitbook/assets/image (5) (1).png" alt=""><figcaption></figcaption></figure>

**DRAWTO**: `(DRAWTO x y width operation stream color dashing)`

Example: `(DRAWTO 120 135 5 ’INVERT my.window)`

<figure><img src=".gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

**DRAWCIRCLE**: `(DRAWCIRCLE centerx centery radius brush dashing stream)`

Example: `(DRAWCIRCLE 150 100 30 ’(VERTICAL 5) NIL my.window)`

<figure><img src=".gitbook/assets/image (2) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

**FILLCIRCLE**: `(FILLCIRCLE centerx centery radius texture stream)`

Example: `(FILLCIRCLE 200 150 10 GRAYSHADE my.window)`

<figure><img src=".gitbook/assets/image (7) (1).png" alt=""><figcaption></figcaption></figure>

