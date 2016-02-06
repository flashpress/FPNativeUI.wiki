```ActionScript
import ru.flashpress.nui.events.FPSearchBarEvent;
import ru.flashpress.nui.view.FPSearchBar;
import ru.flashpress.nui.FPNativeUI;
import flash.geom.Rectangle;

FPNativeUI.init();
//
var searchBar:FPSearchBar = new FPSearchBar();
searchBar.frame = new Rectangle(10, 50, 300, 50);
//
searchBar.stage.addChild(searchBar);
searchBar.addEventListener(FPSearchBarEvent.SEARCH, searchHandler);


function searchHandler(event:FPSearchBarEvent):void
{
	trace(event.text, searchBar.text);
}
```