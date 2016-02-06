```ActionScript
import ru.flashpress.nui.view.control.FPSlider;
import ru.flashpress.nui.events.FPSliderEvent;
import ru.flashpress.nui.FPNativeUI;

FPNativeUI.init();
//
var slider:FPSlider = new FPSlider();
slider.x = 10;
slider.y = 50;
//
slider.stage.addChild(slider);
slider.addEventListener(FPSliderEvent.VALUE_CHANGED, valueChangeHandler);

function valueChangeHandler(event:FPSliderEvent):void
{
	trace(event.value, slider.value);
}
```