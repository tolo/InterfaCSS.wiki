## Element names (TODO)
The element name specifies the view class to use.

## Attributes (TODO)
* `id`
* `class` - style class
* `property`
* `prototype`
* `prototypeScope` - parent or global
* `addSubview` - add as subview (YES/NO)
* `implementation` - custom implementation class name
* `layoutClass` - UICollectionViewLayout class name


## Example: 

    <?xml version="1.0" encoding="UTF-8"?>
    <view class="prototypeExampleMainView">
        <label property="mainTitleLabel" class="mainTitleLabel"/>
        <label property="mainSubtitleLabel" class="mainSubtitleLabel"/>
        
        <tableview property="tableView" class="prototypeExampleTable">
            <!-- Example on how you can create a prototype UITableViewCell: -->
            <tableViewCell prototype="prototypeExampleCell" class="prototypeExampleCell" impl="PrototypeExampleCell">
                <label property="label1" class="prototypeExampleCellLabel1"/>
                <label property="label2" class="prototypeExampleCellLabel2"/>
                <label property="label3" class="prototypeExampleCellLabel3"/>
                
                <!-- Example on how you can directly set the backgroundView and selectedBackgroundView properties of a UITableViewCell: -->
                <view property="backgroundView" class="cellBackgroundView" add="NO"/>
                <view property="selectedBackgroundView" class="cellBackgroundViewSelected" add="NO"/>
            </tableViewCell>
        </tableview>
        
    </view>
