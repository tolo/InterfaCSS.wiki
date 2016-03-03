## Introduction
Besides supporting creation of UI elements via various factory methods, `ISSViewBuilder` also supports using an XML file for defining a complete view hierarchy. 

The file can either be loaded from the mail bundle like this:

```objective-c
+ (ISSRootView*) loadViewHierarchyFromMainBundleFile:(NSString*)fileName fileOwner:(id)fileOwner
```

or from an arbitrary location like this:

```objective-c
+ (ISSRootView*) loadViewHierarchyFromFile:(NSString*)fileName fileOwner:(id)fileOwner
```


## Element names
The element name specifies the view class to use. The supported elements are currently:

* `collectionView` - UICollectionView
* `imageView` - UIImageView
* `scrollView` - UIScrollView
* `tableView` - UITableView
* `view` - UIView
* `webView` - UIWebView
* `activityIndicator` - UIActivityIndicatorView
* `button` - UIButton
* `collectionViewCell` - UICollectionViewCell
* `label` - UILabel
* `progressView` - UIProgressView
* `slider` - UISlider
* `stepper` - UIStepper
* `switch` - UISwitch
* `textfield` - UITextField
* `textview` - UITextView
* `tableviewCell` - UITableViewCell
* `YourOwnClassName` - Creates an instance of your custom class and adds it to the view hierarchy

## Attributes
* `id` - a string used to (uniquely) identify the element. This can be used as an element id selector in stylesheets (which is useful when for instance using `ISSLayout`) and is also exposed by the property `elementIdISS` in [`UIView+InterfaCSS.h`](../../blob/master/InterfaCSS/UI/UIView+InterfaCSS.h).
* `class` - style class (multiple classes are separated by whitespace)
* `property` - the name of a property in the closest parent element, or the specified `fileOwner`, to which a reference to the created element will be assigned.
* `layout` - an [ISSLayout](https://github.com/tolo/InterfaCSS/wiki/ISSLayout-Reference) definition
* `prototype` - specifies the name of a [prototype](https://github.com/tolo/InterfaCSS/wiki/Using-InterfaCSS#prototypes). When this attribute is specified, the element will not be directly added to the view hierarchy - instead, only a prototype will be registered.
* `prototypeScope` - `parent` (meaning that the prototype only will be available within/below the parent element)  or `global`
* `addSubview` - add as subview (`YES`/`NO`, default is `YES`)
* `implementation` - custom implementation class name - overrides the default class name corresponding to the tag name
* `layoutClass` - UICollectionViewLayout class name
* `accessibilityIdentifier' - UIAccessibilityIdentification.accessibilityIdentifier - used for [UI Testing](https://developer.apple.com/library/tvos/documentation/DeveloperTools/Conceptual/InstrumentsUserGuide/UIAutomation.html)


## Example: 

    <?xml version="1.0" encoding="UTF-8"?>
    <view class="prototypeExampleMainView">
        <label id="mainTitleLabel"/>
        <label property="mainSubtitleLabel" class="mainSubtitleLabel"/>
        
        <tableview property="tableView" class="prototypeExampleTable" accessibilityIdentifer="mainTable">
            <!-- Example on how you can create a prototype UITableViewCell: -->
            <tableViewCell prototype="prototypeExampleCell" class="prototypeExampleCell" impl="PrototypeExampleCell">
                <label property="label1" class="prototypeExampleCellLabel1"/>
                
                <!-- Example on how you can directly set the backgroundView and selectedBackgroundView properties of a UITableViewCell: -->
                <view property="backgroundView" class="cellBackgroundView" add="NO"/>
                <view property="selectedBackgroundView" class="cellBackgroundViewSelected" add="NO"/>
            </tableViewCell>
        </tableview>
        
    </view>