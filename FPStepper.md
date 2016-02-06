```ActionScript
import ru.flashpress.nui.events.FPStepperEvent;
import ru.flashpress.nui.view.control.FPStepper;
import ru.flashpress.nui.FPNativeUI;

FPNativeUI.init();
//
var stepper:FPStepper = new FPStepper();
stepper.x = 10;
stepper.y = 50;
//
stepper.stage.addChild(stepper);
stepper.addEventListener(FPStepperEvent.VALUE_CHANGED, valueChangeHandler);


function valueChangeHandler(event:FPStepperEvent):void
{
	trace(event.value, stepper.value);
}
```