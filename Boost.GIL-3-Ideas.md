# Status

- Draft under heavy brainstorm
- Accepted ideas are submitted as issues/PRs to [Boost.GIL 3](https://github.com/boostorg/gil/projects/2) project.

-----

# Modern C++

- Good outline of the C++11 Metaprogramming by Peter Dimov - [Part 1](http://pdimov.com/cpp2/simple_cxx11_metaprogramming.html) and [Part 2](http://pdimov.com/cpp2/simple_cxx11_metaprogramming_2.html)
- Use Boost.Hana for metaprogramming, defining types like pixel, color spaces, etc.
- make use of c++11 features, like delegating constructor
- using variadic templates will help
- make use of overlapping functionality with boost::geometry, like point type registration. See Andrew Hundt's email from 2013/03/13
- pixel should have a begin() and end() members.
- make Alignment a template parameter for image class
- ~~use boost::fusion for defining pixel and color spaces. See emails~~

-----

# Library structure

- Restructure into folders and make flat files shorter, manageable. See toolbox extension
  - Careful about files reaming (see https://svn.boost.org/trac10/wiki/Guidelines/MaintenanceGuidelines)

-----

# Boost.GIL 3 Documentation

- Structure (prose, API reference)

## Tutorials

Interesting Q&A on Boost mailing list, StackOverflow and other places as candidates for tutorials:

- [Using gil with windows bitmaps](https://lists.boost.org/boost-users/2011/11/71646.php)
- [Array to image](https://lists.boost.org/boost-users/2011/11/72084.php) (also Windows bitmap)
   - [Array to image](https://lists.boost.org/boost-users/2011/11/72087.php) solution (also posted to http://esoerik.blogspot.com/2011/04/overriding-boostgils-from-rgba-color.html)

-----

# Performance

- Use OpenCV as backend?

-----

# New type for subsampled image

- image class has a boolean template parameter defining wheather or not an image is planar.
- view_t is defined with view_type_from_pixel
- if planar == true then special allocate_( ... )

-----

# Extension: IO

## Add support for low level image libs

- http://lodev.org/lodepng/
- https://github.com/nothings/stb
- https://github.com/supotmaild/Tiny_Jpeg

Designing a JPEG Decoder & Source Code
- https://www.impulseadventure.com/photo/jpeg-decoder.html

## Raw format

Understanding What is stored in a Canon RAW .CR2 file, How and Why
- https://github.com/lclevy/canon_cr3
- http://lclevy.free.fr/cr2/

## Windows natives support

- WIC
- [Device Independent Bitmap](https://msdn.microsoft.com/en-us/library/windows/desktop/dd183562(v=vs.85).aspx)

## GDAL support

- http://gdal.org is a library for raster geospatial data formats.
- GDAL support for IOv2 prototype: https://github.com/mloskot/boost-gil-workshop/tree/gil-io2-gdal/

## JPEG XR support

- aka HD Photo (formerly Windows Media Photo)
- Windows native JPEG XR codec is available through the Windows Imaging Component (WIC)
- Microsoft developed as reference implementation in `jxrlib`. It used to be at http://jxrlib.codeplex.com and now is community-maintained at https://github.com/4creators/jxrlib/, available also via [vcpkg port](https://github.com/Microsoft/vcpkg/blob/master/ports/jxrlib).

## BPG support

This is a curious format, could be interesting, for comparative tests, etc.

- https://bellard.org/bpg/
- https://en.wikipedia.org/wiki/Better_Portable_Graphics

## Others

- https://github.com/psiha/gil offers alternative GIL.IO implementation with [list of feature here](https://github.com/psiha/gil/tree/master/libs/gil/io2/doc). Might inspire further improvements in current implementation.

----

# Interoperability with similar libraries

- [A Proposal to Add 2D Graphics Rendering and Display to C++](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0267r7.pdf)
- [AntiGrain](http://antigrain.com/)
- [pixman](http://www.pixman.org/)
- [gegl](https://en.wikipedia.org/wiki/GEGL)
    [New hardware acceleration code landed to upstream GEGL, from 03/21/2012](http://libregraphicsworld.org/blog/entry/new-hardware-acceleration-code-landed-to-upstream-gegl)

http://developers.slashdot.org/story/14/01/04/2115249/cairo-2d-graphics-may-become-part-of-iso-c

-----

# Extension: Color Management

Lea Verou writes:
To accurately convert values from RGB to CMYK and vice versa, the way Photoshop does, you need to use an ICC color profile. All the simple algorithmic solutions you'll find in the interwebs (like the one posted above) are inacurrate and produce colors that are outside the CMYK color gamut (for example they convert CMYK(100, 0, 0, 0) to rgb(0, 255, 255) which is obviously wrong since rgb(0, 255, 255) can't be reproduced with CMYK). Look into the java.awt.color.ICC_ColorSpace and java.awt.color.ICC_Profile classes for converting colors using ICC color profiles. As for the color profile files themselves, Adobe distributes them for free.
(http://stackoverflow.com/questions/4858131/rgb-to-cmyk-and-back-algorithm)

book
http://www.amazon.com/Color-Management-Understanding-Profiles-Technology/dp/0470058250/ref=sr_1_1?ie=UTF8&qid=1360260936&tag=fithfi-20

web resources:
http://www.color.org/faqs.xalter
http://en.wikipedia.org/wiki/ICC_profile

implementations
https://docs.oracle.com/javase/7/docs/api/java/awt/color/ICC_ColorSpace.html

## Better YUV

http://en.wikipedia.org/wiki/Common_Intermediate_Format

Some Links:

- http://www.sunrayimage.com/examples.html
- http://trace.eas.asu.edu/yuv/
- http://fourcc.org/yuv.php
- http://softpixel.com/~cwright/programming/colorspace/yuv/

-----

# Old bag

These ideas are old and might be obsolete.

- make sure not only integral types can the base type when creating a pixel type. See packed_pixel_t
- outsource io_new's bit_operations
- outsource io_new's io_devices
- look at the cairo proposal: https://groups.google.com/a/isocpp.org/forum/#!msg/graphics/UfvaqOyQbQ4/mv0CJS2mRtYJ with reference implementation: https://github.com/mikebmcl/N3888_RefImpl

