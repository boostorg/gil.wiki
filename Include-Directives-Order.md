The [CONTRIBUTING](https://github.com/boostorg/gil/blob/develop/CONTRIBUTING.md) guide recommends to make sure that headers are _self-contained_, i.e. that they include all headers they need. In other words, no header should (implicitly) rely on other headers to include some other header it requires.

One technique that helps to ensure a header is as self-contained as possible is to order include directives _from specific to general_, like so:

* Group `#include` directives and order alphabetically within each group, as follows:
    * In headers of GIL core and extensions:
      1. `#include <boost/gil/extension/*.hpp>`
      2. `#include <boost/gil/*.hpp>`
      3. `#include <boost/*.hpp>`
      4. C++ standard library headers
      5. Other third-party and system headers
    * In programs for tests and examples:
      1. `#include <boost/gil/*.hpp>`
      2. `#include <boost/*.hpp>`
      3. C++ standard library headers
      4. Other third-party and system headers
      5. `#include "xxx.hpp"` for directory local headers
