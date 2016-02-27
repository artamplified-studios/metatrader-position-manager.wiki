### # How to use

![](http://artamplified.com/misc/images/position-manager-01.png)

In MetaTrader 4 enable expert-advisor.
You can drag position-manager on a chart and a property settings window will pop-up.  
In the pop-up window select the inputs tab to see the default settings.  
You can change the default settings to your liking.  
At time of writing the amountPartialTarget has been tested with 2 as its default.

![](http://artamplified.com/misc/images/position-manager-02.png)
When opening a trade default settings are being applied for stops and profit target.
On the chart 2 horizontal dash lines will being drawn representing your partial targets.
It will be drawn at 50% and 75% of the default profit target. You can move it around to change the partial targets price.

**Important note!**
Be careful not to set the default profit target to small there will be possibility that stops can not be moved to break even because it's too close to current market price.

![](http://artamplified.com/misc/images/position-manager-03.png)
After partial target has been hit, the position-manager will close half of the position and another half for the second target on the remaining lots. The remaining lots will be used to reach profit target.