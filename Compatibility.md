Ideally, this memorial should be compatible with as many browsers as possible, to make it truly universally accessible.  This page notes, for each feature, which browsers it is compatible with.

Note that even if something breaks for a particular browser, that doesn't mean the page won't work.  In all likelihood, it will result in a small difference, but the page will still function mostly as intended.  This is most likely to be the case if we keep things on the front end simple.

JavaScript
- jQuery 2 is compatible with all new browsers, and is loaded for most of them.
- jQuery 1 is compatible with old versions of IE.  It is loaded through conditional comments; these are ignored as regular comments on non-IE browsers.
- Note that jQuery is not actively tested outside of the major browsers.  While it's unlikely there are major bugs, it would still be worth doing some high-level tests on other browsers.

CSS
- @media queries are not fully supported in IE 8 or less.  However, the default rules should work on such a browser, which would only be used on a desktop.  Just have to test to make sure old IE versions don't go crazy when they see a media query they don't recognize.

HTML
- meta tags -- who knows what they're used for and whether they can interfere with each other?