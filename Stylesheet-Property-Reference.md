### Table of Contents
1. [Property Value Types and Formats](#PropertyValueTypes)  
   1. [Boolean](#Boolean) 
   * [Number](#Number) 
   * [Enum](#Enum) 
   * [Layout](#Layout)
   * [UIEdgeInsets](#UIEdgeInsets)
   * [UIImage](#UIImage)
   * [UIOffset](#UIOffset)
   * [UIFont](#UIFont)
   * [UIColor](#UIColor)
   * [CGRect](#CGRect)
   * [CGPoint](#CGPoint)
   * [CGAffineTransform](#CGAffineTransform) 
   * [NSString](#NSString) 
   * [NSAttributedString](#NSAttributedString) 
* [Property Parameters](#Parameters)  
* [Pseudo Classes](#PseudoClasses)  
* [Property Reference](#Properties)  
  1. [UIView](#UIView)
  * [UIActivityIndicatorView](#UIActivityIndicatorView)
  * [UIBarButtonItem](#UIBarButtonItem)
  * [UIButton](#UIButton) 
  * [UICollectionView](#UICollectionView) 
  * [UIControl](#UIControl) 
  * [UIImageView](#UIImageView) 
  * [UILabel](#UILabel) 
  * [UINavigationBar](#UINavigationBar) 
  * [UIProgressView](#UIProgressView) 
  * [UIScrollView](#UIScrollView) 
  * [UISearchBar](#UISearchBar) 
  * [UISegmentedControl](#UISegmentedControl) 
  * [UISlider](#UISlider) 
  * [UIStepper](#UIStepper) 
  * [UISwitch](#UISwitch) 
  * [UITabBar](#UITabBar) 
  * [UITabBarItem](#UITabBarItem) 
  * [UITableView](#UITableView) 
  * [UITableViewCell](#UITableViewCell) 
  * [UITextField](#UITextField) 
  * [UITextView](#UITextView) 
  * [UIToolbar](#UIToolbar) 
  * [UIWebView](#UIWebView) 


## <a name="PropertyValueTypes">Property Value Types and Formats</a>

As of version 0.9.10, the keyword `current` can be used as a value for any property to instruct InterfaCSS to forgo setting that property. This can for instance be useful to prevent overwriting of a property value when the value has been modified in code, or in case the default value of the property is desired.

### <a name="Boolean">Boolean</a>
* `YES` or `NO` - see `-[NSString boolValue]` for more supported values
* Simple boolean expressions (parsed using `NSPredicate`)

### <a name="Number">Number</a>
* A number - integer or floating point.
* A simple mathematical expression, like `1 + @myVariable * 2` (parsed using `NSExpression`) 

### <a name="Enum">Enum</a>
Property dependent, but always a expressed as a string on the form `enumValue` (i.e. no quotes). The enum value can either be the full enum name (e.g. `UIActivityIndicatorViewStyleWhiteLarge`) or a shorthand form, which can be derived by removing the enum type prefix from the enum name (e.g. `whiteLarge`).

### <a name="Layout">Layout</a>
See [ISSLayout Reference](https://github.com/tolo/InterfaCSS/wiki/ISSLayout-Reference).

### <a name="UIEdgeInsets">UIEdgeInsets</a>
* `insets(top, left, bottom, right)`

### <a name="UIImage">UIImage</a>
* `image.png` or `image(image.png)`
* `image(image.png, leftCapWidth, topCapHeight)` 
  * Uses `[UIImage stretchableImageWithLeftCapWidth:topCapHeight]`
* `image(image.png, top, left, bottom, right)` 
  * Uses `[UIImage resizableImageWithCapInsets:]`
* Quotes around filename are optional

### <a name="UIOffset">UIOffset</a>
* `offset(horizontal, vertical)`

### <a name="UIFont">UIFont</a>
* `font-name size`, for example: `HelveticaNeue-Medium 14`

Also, the following functions can be applied to fonts, to produce a new font value
* `bigger(font, sizeIncrement)`
* `smaller(font, sizeDecrement)`
* `fontWithSize(font, size)`

### <a name="UIColor">UIColor</a>
* `rgb(r, g, b)` - example: `rgb(255, 128, 0)`
* `rgba(r, g, b, a)` - example: `rgba(255, 128, 0, 0.5)`
* Hex string, i.e. `#ffffff`
* UIColor predefined colors, i.e. `red`, `darkGray`
* Create pattern image color by specifying an [`image value`](#UIImage)

Furthermore, the following functions can be applied to colors, to produce new colors:
* `darken(color, percent)`
* `lighten(color, percent)`
* `saturate(color, percent)`
* `desaturate(color, percent)`
* `fadein(color, percent)`
* `fadeout(color, percent)`
* `gradient(fromColor, toColor)`

Color functions (except gradient) can also be nested, for instance: `fadeout(darken(yellow, 20%), 50%)`

### <a name="CGColor">CGColor</a>
Same as [`UIColor`](#UIColor).

### <a name="CGRect">CGRect</a>

#### Fixed values
`rect(x, y, width, height)` - creates a CGRect with absolute point values

#### Simple parent/window insets
* `parent` - creates a CGRect with the bounds of the parent view
* `parent(xInset, yInset)` - creates a CGRect using the bounds of the parent view and with the specified insets applied (using `CGRectInset`)
* `window` - creates a CGRect with the bounds of the main window
* `window(xInset, yInset)` - creates a CGRect using the bounds of the main window and with the specified insets applied (using `CGRectInset`)

#### Parent-relative sizing and insets
`size(width, height)` - creates a CGRect with width/height in absolute point values or parent relative values. Relative values can either be percentage values like `50%` or the keyword `auto`. The auto keyword is only useful if insets are specified along with the size, for instance: `size(auto, 50%).left(5%).right(50)`. When auto is used, InterfaCSS makes sure that the sum of width/height and insets always adds up to the width/height of the parent. The auto keyword can also be used for insets, for instance to achieve horizontal or vertical centering, e.g: `size(100, 100).left(auto).right(auto)`. 

Insets are specified like this:
  * One at a time: `size(width, height).top(inset).left(inset).bottom(inset).right(inset)` or
  * All at once: `size(width, height).insets(topInset, leftInset, bottomInset, rightInset)`


#### Size-to-fit
`sizeToFit(width, height)` - creates a CGRect by calling `-[UIView sizeThatFits:]`, using width & height (in absolute point values or parent relative (percentage) values) as parameter. Insets can be used in the same way as specified above.


### <a name="CGPoint">CGPoint</a>
* `point(width, height)` - creates a CGPoint with absolute point values
* `parent` - creates a CGPoint centered in the parent view
* `parent(xOffset, yOffset)` - creates a CGPoint centered in the parent view, with the specified offset
* `window` - creates a CGPoint centered in the main window
* `window(xOffset, yOffset)` - creates a CGPoint centered in the main window, with the specified offset

### <a name="CGSize">CGSize</a>
* `size(width, height)`


### <a name="CGAffineTransform">CGAffineTransform</a>
* `rotate(degrees)`
* `translate(xOffset, yOffset)`
* `scale(xScale, yScale)`
* Combine one or more of the three transforms by separating them with whitespace.

### <a name="NSString">NSString</a>
* `"A String"`
* `'A String'`
* `AString`
* You can also make strings localized (`NSLocalizedString`) like this: `L("string")` or `localized("string")`

### <a name="NSAttributedString">NSAttributedString</a>
Attributed strings are specified on the form 

```"substring1" (attribute: value, ...), "substring2" (attribute: value, ...), ...```
 
The following attributes may be specified for attributed strings:

* [`font`](#UIFont) - `NSFontAttributeName`
* [`backgroundColor`](#UIColor) - `NSBackgroundColorAttributeName`
* [`foregroundColor` or `color`](#UIColor) - `NSForegroundColorAttributeName`
* [`ligature`](#Number) - `NSLigatureAttributeName`
* [`kern`](#Number) - `NSKernAttributeName`
* [`strikethroughStyle`](#Number) - `NSStrikethroughStyleAttributeName`
* [`underlineStyle`](#Number) - `NSUnderlineStyleAttributeName`
* [`strokeColor`](#UIColor) - `NSStrokeColorAttributeName`
* [`strokeWidth`](#Number) - `NSStrokeWidthAttributeName`
* [`baselineOffset`](#Number) - `NSBaselineOffsetAttributeName`
* [`underlineColor`](#UIColor) - `NSUnderlineColorAttributeName`
* [`strikethroughColor`](#UIColor) - `NSStrikethroughColorAttributeName`
* [`obliqueness`](#Number) - `NSObliquenessAttributeName`
* [`expansion`](#Number) - `NSExpansionAttributeName` 

Example: 
`attributedText: "hello" (font: HelveticaNeue-Medium 12, color: orange, baselineOffset: 1) " world" (font: HelveticaNeue-Bold 14, color: red);`


## <a name="Parameters">Property Parameters</a>
Some properties support specifying a set of parameters (or conditions) after the property name. These parameters are always expressed as enumeration values, see each property for supported types and the order of the parameters. Parameters are expressed like this: `titleColor(highlighted): red`. Multiple parameter values are separated by comma (`,`).

Below is a reference of the supported parameter types and possible values:

* <a name="ControlState">Control state parameters</a>: 
  * **normal** : `UIControlStateNormal`
  * **normalHighlighted** : `UIControlStateNormal | UIControlStateHighlighted`
  * **highlighted** : `UIControlStateNormal | UIControlStateHighlighted`
  * **selected** : `UIControlStateSelected` 
  * **selectedHighlighted** : `UIControlStateSelected | UIControlStateHighlighted` 
  * **disabled** : `UIControlStateDisabled`

* <a name="BarMetrics">Bar metrics</a>: 
  * **metricsDefault** : `UIBarMetricsDefault`
  * **metricsLandscapePhone** : `UIBarMetricsLandscapePhone`
  * **metricsLandscapePhonePrompt** : `UIBarMetricsLandscapePhonePrompt`
  * **metricsDefaultPrompt** : `UIBarMetricsDefaultPrompt`

* <a name="SegmentControl">Segment control segments</a>: 
  * **segmentAny** : `UISegmentedControlSegmentAny`
  * **segmentLeft** : `UISegmentedControlSegmentLeft`
  * **segmentCenter** : `UISegmentedControlSegmentCenter`
  * **segmentRight** : `UISegmentedControlSegmentRight`
  * **segmentAlone** : `UISegmentedControlSegmentAlone`

* <a name="BarPosition">Bar position</a>: 
  * **barPositionAny** : `UIBarPositionAny`
  * **barPositionBottom** : `UIBarPositionBottom`
  * **barPositionTop** : `UIBarPositionTop`
  * **barPositionTopAttached** : `UIBarPositionTopAttached`

* <a name="SearchBar">Search bar</a>: 
  * **iconBookmark** : `UISearchBarIconBookmark`
  * **iconClear** : `UISearchBarIconClear`
  * **iconResultsList** : `UISearchBarIconResultsList`
  * **iconSearch** : `UISearchBarIconSearch`


## <a name="PseudoClasses">Pseudo classes</a>
The following size classes may be used in style declarations, to impose conditions on when a specific style is active or not:

### Interface orientation
* landscape
* landscapeLeft
* landscapeRight
* portrait
* portraitUpright
* portraitUpsideDown

### Device type
* pad
* phone
* tv

### Size classes
* regularWidth
* compactWidth
* regularHeight
* compactHeight

### OS version and device model
* minosversion 
* maxosversion 
* devicemodel

### Screen dimensions
* screenwidth 
* screenwidthlessthan 
* screenwidthgreaterthan 
* screenheight 
* screenheightlessthan 
* screenheightgreaterthan

### UI element state
* enabled
* disabled

### Structural
* nthchild
* nthlastchild
* onlychild
* firstchild
* lastchild
* nthoftype
* nthlastoftype
* onlyoftype
* firstoftype
* lastoftype
* empty


## <a name="Properties">Property Reference</a>

Below is a listing of all supported properties, listed under the UIKit class they belong to. 

### <a name="UIView">UIView</a>
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
alpha | [`Number`](#Number) |  | 
autoresizesSubviews | [`Boolean`](#Boolean) |  | 
autoresizingMask | [`Enum`](#Enum) | left, none, bottom, right, width, height, top | 
backgroundColor | [`UIColor`](#UIColor) |  | 
bounds | [`CGRect`](#CGRect) |  | 
center | [`CGPoint`](#CGPoint) |  | 
clearsContextBeforeDrawing | [`Boolean`](#Boolean) |  | 
clipsToBounds | [`Boolean`](#Boolean) |  | 
contentMode | [`Enum`](#Enum) | top, redraw, scaleToFill, bottomLeft, bottomRight, scaleAspectFit, topRight, bottom, scaleAspectFill, topLeft, right, left, center | 
contentScaleFactor | [`Number`](#Number) |  | 
exclusiveTouch | [`Boolean`](#Boolean) |  | 
frame | [`CGRect`](#CGRect) |  | 
hidden | [`Boolean`](#Boolean) |  | 
(*layer.*)anchorPoint | [`CGPoint`](#CGPoint) |  | 
(*layer.*)borderColor | [`CGColor`](#CGColor) |  | 
(*layer.*)borderWidth | [`Number`](#Number) |  | 
(*layer.*)cornerRadius | [`Number`](#Number) |  | 
layout | [`Layout`](#Layout) |  | 
layoutMargins | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
multipleTouchEnabled | [`Boolean`](#Boolean) |  | 
opaque | [`Boolean`](#Boolean) |  | 
tintAdjustmentMode | [`Enum`](#Enum) | normal, dimmed, automatic | 
tintColor | [`UIColor`](#UIColor) |  | 
transform | [`CGAffineTransform`](#CGAffineTransform) |  | 
userInteractionEnabled | [`Boolean`](#Boolean) |  | 

### <a name="UIActivityIndicatorView">UIActivityIndicatorView</a>
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
activityIndicatorViewStyle | [`Enum`](#Enum) | white, whiteLarge, gray | 
color | [`UIColor`](#UIColor) |  | 
hidesWhenStopped | [`Boolean`](#Boolean) |  | 

### <a name="UIBarButtonItem">UIBarButtonItem</a>
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
backButtonBackgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics)
backButtonBackgroundVerticalPositionAdjustment | [`Number`](#Number) |  | [`UIBarMetrics`](#BarMetrics)
backButtonTitlePositionAdjustment | [`UIOffset`](#UIOffset) |  | [`UIBarMetrics`](#BarMetrics)
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
backgroundVerticalPositionAdjustment | [`Number`](#Number) |  | [`UIBarMetrics`](#BarMetrics)
enabled | [`Boolean`](#Boolean) |  | 
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
image | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
imageInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
landscapeImagePhone | [`UIImage`](#UIImage) |  | 
landscapeImagePhoneInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
shadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
shadowOffset | [`UIOffset`](#UIOffset) |  | [`UIControlState`](#ControlState)
style | [`Enum`](#Enum) | plain, done, bordered | 
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
title | [`NSString`](#NSString) |  | 
titlePositionAdjustment | [`UIOffset`](#UIOffset) |  | [`UIBarMetrics`](#BarMetrics)
width | [`Number`](#Number) |  | 

### <a name="UIButton">UIButton</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
adjustsImageWhenDisabled | [`Boolean`](#Boolean) |  | 
adjustsImageWhenHighlighted | [`Boolean`](#Boolean) |  | 
attributedTitle | [`NSAttributedString`](#NSAttributedString) |  | 
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
contentEdgeInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
image | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
imageEdgeInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
reversesTitleShadowWhenHighlighted | [`Boolean`](#Boolean) |  | 
showsTouchWhenHighlighted | [`Boolean`](#Boolean) |  | 
title | [`NSString`](#NSString) |  | [`UIControlState`](#ControlState)
titleColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
titleEdgeInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
titleShadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
*titleLabel* <sup>[*](#footnote-*)</sup> | [`UILabel`](#UILabel) |  | 
*imageView* <sup>[*](#footnote-*)</sup> | [`UIImageView`](#UIImageView) |  | 

### <a name="UICollectionView">UICollectionView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
allowsMultipleSelection | [`Boolean`](#Boolean) |  | 
allowsSelection | [`Boolean`](#Boolean) |  | 
*nested flow layout properties*  | *TODO* |  | 

### <a name="UIControl">UIControl</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
contentHorizontalAlignment | [`Enum`](#Enum) | left, fill, right, center | 
contentVerticalAlignment | [`Enum`](#Enum) | top, bottom, fill, center | 
enabled | [`Boolean`](#Boolean) |  | 
highlighted | [`Boolean`](#Boolean) |  | 
selected | [`Boolean`](#Boolean) |  | 

### <a name="UIImageView">UIImageView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
highlightedImage | [`UIImage`](#UIImage) |  | 
image | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)

### <a name="UILabel">UILabel</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
adjustsFontSizeToFitWidth | [`Boolean`](#Boolean) |  | 
attributedText | [`NSAttributedString`](#NSAttributedString) |  | 
baselineAdjustment | [`Enum`](#Enum) | none, alignBaselines, alignCenters | 
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
highlightedTextColor | [`UIColor`](#UIColor) |  | 
lineBreakMode | [`Enum`](#Enum) | wordWrapping, charWrapping, clipping, truncatingHead, truncatingTail, truncatingMiddle | 
minimumFontSize | [`Number`](#Number) |  | 
minimumScaleFactor | [`Number`](#Number) |  | 
numberOfLines | [`Number`](#Number) |  | 
preferredMaxLayoutWidth | [`Number`](#Number) |  | 
shadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
shadowOffset | [`UIOffset`](#UIOffset) |  | [`UIControlState`](#ControlState)
text | [`NSString`](#NSString) |  | 
textAlignment | [`Enum`](#Enum) | left, right, center | 
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)

### <a name="UINavigationBar">UINavigationBar</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
backIndicatorImage | [`UIImage`](#UIImage) |  | 
backIndicatorTransitionMaskImage | [`UIImage`](#UIImage) |  | 
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
barStyle | [`Enum`](#Enum) | default, blackTranslucent, black, blackOpaque | 
barTintColor | [`UIColor`](#UIColor) |  | 
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
shadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
shadowImage | [`UIImage`](#UIImage) |  | [`UIBarPosition`](#BarPosition)
shadowOffset | [`UIOffset`](#UIOffset) |  | [`UIControlState`](#ControlState)
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
translucent | [`Boolean`](#Boolean) |  | 

### <a name="UIProgressView">UIProgressView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
progressImage | [`UIImage`](#UIImage) |  | 
progressTintColor | [`UIColor`](#UIColor) |  | 
progressViewStyle | [`Enum`](#Enum) | bar, default | 
trackImage | [`UIImage`](#UIImage) |  | 
trackTintColor | [`UIColor`](#UIColor) |  | 

### <a name="UIScrollView">UIScrollView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
alwaysBounceHorizontal | [`Boolean`](#Boolean) |  | 
alwaysBounceVertical | [`Boolean`](#Boolean) |  | 
bounces | [`Boolean`](#Boolean) |  | 
bouncesZoom | [`Boolean`](#Boolean) |  | 
canCancelContentTouches | [`Boolean`](#Boolean) |  | 
contentInset | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
contentOffset | [`CGPoint`](#CGPoint) |  | 
contentSize | [`CGSize`](#CGSize) |  | 
decelerationRate | [`Enum`](#Enum) | fast, normal | 
delaysContentTouches | [`Boolean`](#Boolean) |  | 
directionalLockEnabled | [`Boolean`](#Boolean) |  | 
indicatorStyle | [`Enum`](#Enum) | white, default, black | 
keyboardDismissMode | [`Enum`](#Enum) | none, onDrag, interactive | 
maximumZoomScale | [`Number`](#Number) |  | 
minimumZoomScale | [`Number`](#Number) |  | 
pagingEnabled | [`Boolean`](#Boolean) |  | 
scrollEnabled | [`Boolean`](#Boolean) |  | 
scrollIndicatorInsets | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
scrollsToTop | [`Boolean`](#Boolean) |  | 
showsHorizontalScrollIndicator | [`Boolean`](#Boolean) |  | 
showsVerticalScrollIndicator | [`Boolean`](#Boolean) |  | 

### <a name="UISearchBar">UISearchBar</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
autocapitalizationType | [`Boolean`](#Boolean) |  | 
autocorrectionType | [`Enum`](#Enum) | no, default, yes | 
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
barStyle | [`Enum`](#Enum) | default, blackTranslucent, black, blackOpaque | 
barTintColor | [`UIColor`](#UIColor) |  | 
imageForSearchBarIcon | [`UIImage`](#UIImage) |  | [`UISearchBar`](#SearchBar), [`UIControlState`](#ControlState)
keyboardType | [`Enum`](#Enum) | numbersAndPunctuation, emailAddress, default, numberPad, twitter, webSearch, phonePad, alphabet, decimalPad, namePhonePad, URL, asciiCapable | 
placeholder | [`NSString`](#NSString) |  | 
positionAdjustmentForSearchBarIcon | [`UIOffset`](#UIOffset) |  | [`UISearchBar`](#SearchBar)
prompt | [`NSString`](#NSString) |  | 
scopeBarBackgroundImage | [`UIImage`](#UIImage) |  | 
scopeBarButtonBackgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
scopeBarButtonDividerImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
scopeBarButtonTitleFont | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
scopeBarButtonTitleShadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
scopeBarButtonTitleShadowOffset | [`UIOffset`](#UIOffset) |  | [`UIControlState`](#ControlState)
scopeBarButtonTitleTextColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
searchBarStyle | [`Enum`](#Enum) | prominent, default, minimal | 
searchFieldBackgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
searchFieldBackgroundPositionAdjustment | [`UIOffset`](#UIOffset) |  | 
searchResultsButtonSelected | [`Boolean`](#Boolean) |  | 
searchTextPositionAdjustment | [`UIOffset`](#UIOffset) |  | 
showsBookmarkButton | [`Boolean`](#Boolean) |  | 
showsCancelButton | [`Boolean`](#Boolean) |  | 
showsScopeBar | [`Boolean`](#Boolean) |  | 
showsSearchResultsButton | [`Boolean`](#Boolean) |  | 
spellCheckingType | [`Enum`](#Enum) | no, default, yes | 
text | [`NSString`](#NSString) |  | 
translucent | [`Boolean`](#Boolean) |  | 

### <a name="UISegmentedControl">UISegmentedControl</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
apportionsSegmentWidthsByContent | [`Boolean`](#Boolean) |  | 
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
contentPositionAdjustment | [`UIOffset`](#UIOffset) |  | [`UISegmentedControl`](#SegmentedControl), [`UIBarMetrics`](#BarMetrics)
dividerImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics)
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
shadowColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
shadowOffset | [`UIOffset`](#UIOffset) |  | [`UIControlState`](#ControlState)
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)

### <a name="UISlider">UISlider</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
maximumTrackImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
maximumTrackTintColor | [`UIColor`](#UIColor) |  | 
maximumValueImage | [`UIImage`](#UIImage) |  | 
minimumTrackImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
minimumTrackTintColor | [`UIColor`](#UIColor) |  | 
minimumValueImage | [`UIImage`](#UIImage) |  | 
thumbImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
thumbTintColor | [`UIColor`](#UIColor) |  | 

### <a name="UIStepper">UIStepper</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
autorepeat | [`Boolean`](#Boolean) |  | 
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
continuous | [`Boolean`](#Boolean) |  | 
decrementImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
dividerImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
incrementImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState)
maximumValue | [`Number`](#Number) |  | 
minimumValue | [`Number`](#Number) |  | 
stepValue | [`Number`](#Number) |  | 
wraps | [`Boolean`](#Boolean) |  | 

### <a name="UISwitch">UISwitch</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
offImage | [`UIImage`](#UIImage) |  | 
onImage | [`UIImage`](#UIImage) |  | 
onTintColor | [`UIColor`](#UIColor) |  | 
thumbTintColor | [`UIColor`](#UIColor) |  | 

### <a name="UITabBar">UITabBar</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
barStyle | [`Enum`](#Enum) | default, blackTranslucent, black, blackOpaque | 
barTintColor | [`UIColor`](#UIColor) |  | 
itemPositioning | [`Enum`](#Enum) | fill, centered, automatic | 
itemSpacing | [`Number`](#Number) |  | 
itemWidth | [`Number`](#Number) |  | 
selectedImageTintColor | [`UIColor`](#UIColor) |  | 
selectionIndicatorImage | [`UIImage`](#UIImage) |  | 
shadowImage | [`UIImage`](#UIImage) |  | [`UIBarMetrics`](#BarMetrics)
translucent | [`Boolean`](#Boolean) |  | 

### <a name="UITabBarItem">UITabBarItem</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
selectedImage | [`UIImage`](#UIImage) |  | 
titlePositionAdjustment | [`UIOffset`](#UIOffset) |  | [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)

### <a name="UITableView">UITableView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
allowsMultipleSelection | [`Boolean`](#Boolean) |  | 
allowsMultipleSelectionDuringEditing | [`Boolean`](#Boolean) |  | 
allowsSelection | [`Boolean`](#Boolean) |  | 
allowsSelectionDuringEditing | [`Boolean`](#Boolean) |  | 
estimatedRowHeight | [`Number`](#Number) |  | 
estimatedSectionFooterHeight | [`Number`](#Number) |  | 
estimatedSectionHeaderHeight | [`Number`](#Number) |  | 
rowHeight | [`Number`](#Number) |  | 
sectionFooterHeight | [`Number`](#Number) |  | 
sectionHeaderHeight | [`Number`](#Number) |  | 
sectionIndexBackgroundColor | [`UIColor`](#UIColor) |  | 
sectionIndexColor | [`UIColor`](#UIColor) |  | 
sectionIndexMinimumDisplayRowCount | [`Number`](#Number) |  | 
sectionIndexTrackingBackgroundColor | [`UIColor`](#UIColor) |  | 
separatorColor | [`UIColor`](#UIColor) |  | 
separatorInset | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
separatorStyle | [`Enum`](#Enum) | none, singleLine, singleLineEtched | 
*tableHeaderView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*tableFooterView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 

### <a name="UITableViewCell">UITableViewCell</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
accessoryType | [`Enum`](#Enum) | none, detailButton, disclosureIndicator, disclosureButton, checkmark | 
editing | [`Boolean`](#Boolean) |  | 
editingAccessoryType | [`Enum`](#Enum) | none, detailButton, disclosureIndicator, disclosureButton, checkmark | 
highlighted | [`Boolean`](#Boolean) |  | 
indentationLevel | [`Number`](#Number) |  | 
indentationWidth | [`Number`](#Number) |  | 
selected | [`Boolean`](#Boolean) |  | 
selectionStyle | [`Enum`](#Enum) | gray, none, default, blue | 
separatorInset | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
shouldIndentWhileEditing | [`Boolean`](#Boolean) |  | 
showsReorderControl | [`Boolean`](#Boolean) |  | 
*backgroundView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*contentView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*detailTextLabel* <sup>[*](#footnote-*)</sup> | [`UILabel`](#UILabel) |  | 
*imageView* <sup>[*](#footnote-*)</sup> | [`UIImageView`](#UIImageView) |  | 
*multipleSelectionBackgroundView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*selectedBackgroundView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*textLabel* <sup>[*](#footnote-*)</sup> | [`UILabel`](#UILabel) |  | 

### <a name="UITextField">UITextField</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
adjustsFontSizeToFitWidth | [`Boolean`](#Boolean) |  | 
autocapitalizationType | [`Boolean`](#Boolean) |  | 
autocorrectionType | [`Enum`](#Enum) | no, default, yes | 
attributedText | [`NSAttributedString`](#NSAttributedString) |  | 
background | [`UIImage`](#UIImage) |  | 
borderStyle | [`Enum`](#Enum) | roundedRect, none, bezel, line | 
clearsOnBeginEditing | [`Boolean`](#Boolean) |  | 
clearsOnInsertion | [`Boolean`](#Boolean) |  | 
disabledBackground | [`UIImage`](#UIImage) |  | 
enablesReturnKeyAutomatically | [`Boolean`](#Boolean) |  | 
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
keyboardAppearance | [`Enum`](#Enum) | alert, dark, default, light | 
keyboardType | [`Enum`](#Enum) | numbersAndPunctuation, emailAddress, default, numberPad, twitter, webSearch, phonePad, alpabet, decimalPad, namePhonePad, URL, asciiCapable | 
minimumFontSize | [`Number`](#Number) |  | 
minimumScaleFactor | [`Number`](#Number) |  | 
placeholder | [`NSString`](#NSString) |  | 
returnKeyType | [`Enum`](#Enum) | default, next, route, search, yahoo, done, emergencyCall, send, go, google, join | 
secureTextEntry | [`Boolean`](#Boolean) |  | 
spellCheckingType | [`Enum`](#Enum) | no, default, yes | 
text | [`NSString`](#NSString) |  | 
textAlignment | [`Enum`](#Enum) | left, right, center | 
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
*inputAccessoryView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*inputView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 

### <a name="UITextView">UITextView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
allowsEditingTextAttributes | [`Boolean`](#Boolean) |  | 
autocapitalizationType | [`Boolean`](#Boolean) |  | 
autocorrectionType | [`Enum`](#Enum) | no, default, yes | 
attributedText | [`NSAttributedString`](#NSAttributedString) |  | 
clearsOnInsertion | [`Boolean`](#Boolean) |  | 
dataDetectorTypes | [`Enum`](#Enum) | all, none, calendarEvent, link, address, phoneNumber | 
editable | [`Boolean`](#Boolean) |  | 
enablesReturnKeyAutomatically | [`Boolean`](#Boolean) |  | 
font | [`UIFont`](#UIFont) |  | [`UIControlState`](#ControlState)
keyboardAppearance | [`Enum`](#Enum) | alert, dark, default, light | 
keyboardType | [`Enum`](#Enum) | numbersAndPunctuation, emailAddress, default, numberPad, twitter, webSearch, phonePad, alpabet, decimalPad, namePhonePad, URL, asciiCapable | 
placeholder | [`NSString`](#NSString) |  | 
returnKeyType | [`Enum`](#Enum) | default, next, route, search, yahoo, done, emergencyCall, send, go, google, join | 
secureTextEntry | [`Boolean`](#Boolean) |  | 
selectable | [`Boolean`](#Boolean) |  | 
spellCheckingType | [`Enum`](#Enum) | no, default, yes | 
text | [`NSString`](#NSString) |  | 
textAlignment | [`Enum`](#Enum) | left, right, center | 
textColor | [`UIColor`](#UIColor) |  | [`UIControlState`](#ControlState)
textContainerInset | [`UIEdgeInsets`](#UIEdgeInsets) |  | 
*inputAccessoryView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 
*inputView* <sup>[*](#footnote-*)</sup> | [`UIView`](#UIView) |  | 

### <a name="UIToolbar">UIToolbar</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
backgroundImage | [`UIImage`](#UIImage) |  | [`UIControlState`](#ControlState), [`UIBarMetrics`](#BarMetrics), [`UIBarPosition`](#BarPosition)
barStyle | [`Enum`](#Enum) | default, blackTranslucent, black, blackOpaque | 
barTintColor | [`UIColor`](#UIColor) |  | 
shadowImage | [`UIImage`](#UIImage) |  | [`UIBarPosition`](#BarPosition)
translucent | [`Boolean`](#Boolean) |  | 

### <a name="UIWebView">UIWebView</a> 
Class | Type | Enum values | Parameter values 
--- | --- | --- | ---
allowsInlineMediaPlayback | [`Boolean`](#Boolean) |  | 
dataDetectorTypes | [`Enum`](#Enum) | all, none, calendarEvent, link, address, phoneNumber | 
gapBetweenPages | [`Number`](#Number) |  | 
keyboardDisplayRequiresUserAction | [`Boolean`](#Boolean) |  | 
mediaPlaybackAllowsAirPlay | [`Boolean`](#Boolean) |  | 
mediaPlaybackRequiresUserAction | [`Boolean`](#Boolean) |  | 
pageLength | [`Number`](#Number) |  | 
paginationBreakingMode | [`Enum`](#Enum) | page, column | 
paginationMode | [`Enum`](#Enum) | bottomtotop, righttoleft, toptobottom, lefttoright, unpaginated | 
scalesPageToFit | [`Boolean`](#Boolean) |  | 
suppressesIncrementalRendering | [`Boolean`](#Boolean) |  | 



<a name="footnote-*">* *Valid prefix for nested properties*</a>