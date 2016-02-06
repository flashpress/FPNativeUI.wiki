```ActionScript
import flash.geom.Rectangle;
import ru.flashpress.nui.events.FPPickerEvent;
import ru.flashpress.nui.view.system.FPWindowView;
import ru.flashpress.nui.FPNativeUI;
import ru.flashpress.nui.view.control.FPPicker;

FPNativeUI.init();
//
var w:int = Capabilities.screenResolutionX;
var h:int = Capabilities.screenResolutionY;
//
var bounds:Rectangle = new Rectangle(0, h-400, w, 400);
//
var picker:FPPicker = new FPPicker();
picker.frame = bounds;
//
picker.stage.addChild(picker);
picker.addEventListener(FPPickerEvent.SELECTED, valueChangeHandler);
//
var components:int = 5;
var rows:int = 10;
var dataSources:Array = [];
for (var i:int=0; i<components; i++) {
	dataSources[i] = [];
	for (var j:int=0; j<rows; j++) {
		dataSources[i][j] = j+'x'+i;
	}
}
picker.init(rows, components);
picker.dataSource = dataSources;
picker.reload();

function valueChangeHandler(event:FPPickerEvent):void
{
	trace(event.component, event.row);
}
```