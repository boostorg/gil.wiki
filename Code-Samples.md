Gil strength is its expressioveness by using concepts and plenty of meta-programming. This makes gil hard to learn and worse hard to extend without creating a mess.

This wiki will show some of the power of gil.

```
// Always assume
using namespace std;
using namespace boost::gil;
```

# color spaces

How to get the color space type from an image/view
```
typedef rgb8_image_t image_t;
typedef typename color_space_type<image_t::view_t::value_type>::type colour_space_t;

```





