```ActionScript
import ru.flashpress.nui.view.control.FPPageControl;
import ru.flashpress.nui.FPNativeUI;
import ru.flashpress.nui.events.FPPageControlEvent;
import flash.geom.Rectangle;

FPNativeUI.init();

var pageControl:FPPageControl = new FPPageControl();
pageControl.frame = new Rectangle(10, 50, 300, 40);
pageControl.cornerRadius = 15;
pageControl.currentPage = 3;
pageControl.pagesCount = 10;
pageControl.backgroundColor = 0x99ff0000;
//
pageControl.stage.addChild(pageControl);
pageControl.addEventListener(FPPageControlEvent.VALUE_CHANGED, valueChangeHandler);

function valueChangeHandler(event:FPPageControlEvent):void
{
	trace(event.page, pageControl.currentPage);
}
```