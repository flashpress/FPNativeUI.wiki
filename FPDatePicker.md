```ActionScript
import flash.system.Capabilities;
import flash.geom.Rectangle;
import ru.flashpress.nui.view.control.FPDatePicker;
import ru.flashpress.nui.events.FPDatePickerEvent;
import ru.flashpress.nui.FPNativeUI;

FPNativeUI.init();
//
var w:int = Capabilities.screenResolutionX;
var h:int = Capabilities.screenResolutionY;
//
var bounds:Rectangle = new Rectangle(0, h-400, w, 400);
//
var datePicker:FPDatePicker = new FPDatePicker();
datePicker.frame = bounds;
//
datePicker.stage.addChild(datePicker);
datePicker.addEventListener(FPDatePickerEvent.VALUE_CHANGED, valueChangeHandler);


function valueChangeHandler(event:FPDatePickerEvent):void
{
	trace(event.date);
}
```