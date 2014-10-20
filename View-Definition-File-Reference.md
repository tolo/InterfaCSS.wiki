More documentation coming soon. Here is an example for now: 

    <?xml version="1.0" encoding="UTF-8"?>
    <view class="prototypeExampleMainView">
        <label property="mainTitleLabel" class="mainTitleLabel"/>
        <label property="mainSubtitleLabel" class="mainSubtitleLabel"/>
        
        <tableview property="tableView" class="prototypeExampleTable">
            <!-- Example on how you can create a prototype UITableViewCell: -->
            <PrototypeExampleCell prototype="prototypeExampleCell" class="prototypeExampleCell">
                <label property="label1" class="prototypeExampleCellLabel1"/>
                <label property="label2" class="prototypeExampleCellLabel2"/>
                <label property="label3" class="prototypeExampleCellLabel3"/>
                
                <!-- Example on how you can directly set the backgroundView and selectedBackgroundView properties of a UITableViewCell: -->
                <view property="backgroundView" class="cellBackgroundView" add="NO"/>
                <view property="selectedBackgroundView" class="cellBackgroundViewSelected" add="NO"/>
            </PrototypeExampleCell>
        </tableview>
        
    </view>
