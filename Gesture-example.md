```ActionScript
import ru.flashpress.nui.FPNativeUI;
import ru.flashpress.nui.constants.FPGestureTypes;
import ru.flashpress.nui.constants.FPSwipeDirection;
import ru.flashpress.nui.events.FPGestureEvent;
import ru.flashpress.nui.gesture.FPGesture;
import ru.flashpress.nui.gesture.FPLongPressGesture;
import ru.flashpress.nui.gesture.FPPanGesture;
import ru.flashpress.nui.gesture.FPPinchGesture;
import ru.flashpress.nui.gesture.FPRotationGesture;
import ru.flashpress.nui.gesture.FPSwipeGesture;
import ru.flashpress.nui.gesture.FPTapGesture;
import ru.flashpress.nui.view.system.FPStageView;

FPNativeUI.init();

FPStageView.stage.addEventListener(FPGestureEvent.GESTURE_ACTIVATED, gestureActivatedHandler);
FPStageView.stage.addGesture(new FPTapGesture());
FPStageView.stage.addGesture(new FPSwipeGesture(FPSwipeDirection.LEFT));
FPStageView.stage.addGesture(new FPRotationGesture());
FPStageView.stage.addGesture(new FPPinchGesture());
FPStageView.stage.addGesture(new FPPanGesture());
FPStageView.stage.addGesture(new FPLongPressGesture());


function gestureActivatedHandler(event:FPGestureEvent):void
{
    var gesture:FPGesture = event.gesture;
    //
    trace('-------- viewGestureActivatedHandler --------');
    trace(' target:', event.currentTarget);
    trace(' gesture:', gesture);
    trace(' state:', event.state);
    trace(' numberOfTouches:', event.numberOfTouches);
    trace(' location(x, y):', gesture.touch.getLocation());
    //
    switch (gesture.type) {
        case FPGestureTypes.TAP:
            trace(' tap:', event.numberOfTapsRequired, event.numberOfTouchesRequired);
            break;
        case FPGestureTypes.SWIPE:
            trace(' swipe:', event.numberOfTouchesRequired);
            break;
        case FPGestureTypes.ROTATION:
            trace(' rotation:', event.rotation, event.velocity);
            break;
        case FPGestureTypes.PINCH:
            trace(' pinch:', event.scale, event.velocity);
            break;
        case FPGestureTypes.PAN:
            break;
        case FPGestureTypes.LONG_PRESS:
            trace(' longPress:', event.allowableMovement, event.numberOfTapsRequired, event.numberOfTouchesRequired);
            break;
    }
}

```