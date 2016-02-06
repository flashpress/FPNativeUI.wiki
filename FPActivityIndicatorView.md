```ActionScript
import ru.flashpress.nui.view.FPActivityIndicatorView;
import ru.flashpress.nui.FPNativeUI;
import ru.flashpress.nui.constants.FPActivityIndicatorStyle;
import flash.system.Capabilities;
import flash.events.MouseEvent;

FPNativeUI.init();

var activity:FPActivityIndicatorView = new FPActivityIndicatorView(FPActivityIndicatorStyle.WHITE_LARGE);
activity.hidesWhenStopped = false;
activity.color = 0x55ff0000;
activity.stage.addChild(activity);

var center:Point = new Point(Capabilities.screenResolutionX/2, Capabilities.screenResolutionY/2);
activity.center = center;


this.stage.addEventListener(MouseEvent.CLICK, clickHandler);
function clickHandler(event:MouseEvent):void
{
	if (activity.isAnimating) {
		activity.stopAnimating()
	} else {
		activity.startAnimating();
	}
}
```