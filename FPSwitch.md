```ActionScript
import ru.flashpress.nui.events.FPSwitchEvent;
import ru.flashpress.nui.view.control.FPSwitch;
import ru.flashpress.nui.FPNativeUI;

FPNativeUI.init();
//
var switchView:FPSwitch = new FPSwitch();
switchView.x = 10;
switchView.y = 50;
//
switchView.stage.addChild(switchView);
switchView.addEventListener(FPSwitchEvent.VALUE_CHANGED, valueChangeHandler);

function valueChangeHandler(event:FPSwitchEvent):void
{
	trace(event.on, switchView.on);
}
```