# ISSLayout Reference

## Layout attributes
A layout definition consist of a series of layout attributes, separated by a comma (`,`), a dot (`.`) or whitespace, and can look like this:

```css
#element1 {
   layout: size(100, 100), left(10), top(guide.top + 10);
}
#element2 {
   layout: size(100, 2* element1.width), leftTop(10, element1 + 10);
}
```

### Size attributes
* `width(value)`
* `height(value)`
* `size(width value, height value)`
* `sizeToFit(width value, height value)` - The values are used as input to `-[UIView sizeThatFits:]`, and the result is the used as the size of the element

Note: if no size attribute is specified in the layout, the [intrinsic content size](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/#//apple_ref/occ/instm/UIView/intrinsicContentSize) of the element is used.

### Position attributes
* `left(value)`
* `leftMargin(value)` - relative to left layout margin
* `right(value)`
* `rightMargin(value)` - relative to right layout margin
* `top(value)`
* `topMargin(value)` - relative to top layout margin
* `bottom(value)`
* `bottomMargin(value)` - relative to bottom layout margin
* `centerX(value)`
* `centerY(value)`
* `leftTop(left value, top value)` or `topLeft(*left* value, top value)`
* `rightTop(right value, top value)` or `topRight(*right* value, top value)`
* `leftBottom(left value, bottom value)` or `bottomLeft(*left* value, bottom value)`
* `rightBottom(right value, bottom value)` or `bottomRight(*right* value, bottom value)`
* `center(centerX value, centerY value)`

## Attribute values
Attribute values can consist of three separate parts: a multiplier, an element attribute reference and a constant value. The element reference can either be the elementId of another view, `parent` for a reference to the parent element, or `guide`, if you wish to setup a relationship with a layout guide. The attribute part of the element reference is optional, and if left out, an appropriate attribute will be selected (see `Implicit attributes` below).

Below is a list of valid formats for attribute values (multiplier has a default value of `1` and constant has a default value of `0`):

* `multiplier * reference[.attribute] + constant`
* `multiplier * reference[.attribute]`
* `reference[.attribute] + constant`
* `reference[.attribute]`
* `constant`

### Reference attributes
Valid element/parent reference attributes are as follows:

* `width`
* `height`
* `left`
* `leftMargin` - relative to left layout margin
* `right`
* `rightMargin` - relative to right layout margin
* `top`
* `topMargin` - relative to top layout margin
* `bottom`
* `bottomMargin` - relative to bottom layout margin
* `centerX`
* `centerY`

Valid layout guide attributes are as follows:

* `top`
* `center`
* `bottom`

### Implicit attributes
If the attribute in an element reference is left out, an appropriate element attribute is selected like this for a specific layout attribute: 

* width / height - same attribute is used
* For elementId references - the opposing attribute is selected, i.e. `left` for a `right` layout attribute
* For parent references - same attribute is used
* For layout guides - `top` is default

