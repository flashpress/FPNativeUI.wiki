```ActionScript
import ru.flashpress.nui.view.control.FPSegment;
import ru.flashpress.nui.view.text.FPTextField;
import ru.flashpress.nui.view.text.FPTextArea;
import ru.flashpress.nui.view.text.IFPTextInput;
import ru.flashpress.nui.view.FPLabel;
import ru.flashpress.nui.view.box.FPVBox;
import ru.flashpress.nui.core.FPSize;
import ru.flashpress.nui.events.FPSegmentEvent;
import ru.flashpress.nui.constants.FPTextBorderStyle;
import ru.flashpress.nui.constants.FPTextFieldViewMode;
import ru.flashpress.nui.constants.FPTextWritingDirection;
import ru.flashpress.nui.constants.FPTextAlignment;
import ru.flashpress.nui.events.FPTextInputEvent;
import ru.flashpress.nui.events.FPTextFieldEvent;
import ru.flashpress.nui.FPNativeUI;

import flash.geom.Rectangle;
import flash.geom.Point;

var directionSelect:FPSegment;
var textField:FPTextField;
var textArea:FPTextArea;
var label:FPLabel;



FPNativeUI.init();
//
var box:FPVBox = new FPVBox();
box.position = new Point(20, 20);
//
directionSelect = new FPSegment(['NATURAL', 'LTR', 'RTL']);
directionSelect.size = new FPSize(250, 30);
directionSelect.addEventListener(FPSegmentEvent.SELECTED_CHANGE, directionChangeHandler);
//
textField = new FPTextField();
textField.clearButtonMode = FPTextFieldViewMode.ALWAYS;
textField.hideAfterReturn = true;
textField.backgroundColor = 0x66ff0000;
textField.borderStyle = FPTextBorderStyle.ROUNDED_RECT;
textField.size = new FPSize(250, 40);
textField.setFont(8, null);
registerEvents(textField);
//
textArea = new FPTextArea();
var bounds:Rectangle = new Rectangle();
bounds.left = 10;
bounds.top = 10;
bounds.right = 10;
bounds.bottom = 10;
textArea.textContainerInset = bounds;
textArea.cornerRadius = 10;
textArea.borderColor = 0x444444;
textArea.borderWidth = 1;
textArea.size = new FPSize(250, 100);
registerEvents(textArea);
//
//
label = new FPLabel('test label');
label.backgroundColor = 0x99ffff00;
label.size = new FPSize(250, 60);
//
box.stage.addChild(box);
box.addChild(directionSelect);
box.addChild(textField);
box.addChild(textArea);
box.addChild(label);





function directionChangeHandler(event:FPSegmentEvent):void
{
	var direction:int;
	var align:int;
	switch (event.selectedIndex) {
		case 0:
			direction = FPTextWritingDirection.NATURAL;
			align = FPTextAlignment.NATURAL;
			break;
		case 1:
			direction = FPTextWritingDirection.LTR;
			align = FPTextAlignment.LEFT;
			break;
		case 2:
			direction = FPTextWritingDirection.RTL;
			align = FPTextAlignment.RIGHT;
			break;
	}
	textField.textAlignment = align;
	textField.setWritingDirection(direction);
	//
	textArea.textAlignment = align;
	textArea.setWritingDirection(direction);
}

function registerEvents(input:IFPTextInput):void
{
	input.addEventListener(FPTextInputEvent.EDITING_CHANGE, textEventHandler);
	input.addEventListener(FPTextInputEvent.EDITING_BEGIN, textEventHandler);
	input.addEventListener(FPTextInputEvent.EDITING_END, textEventHandler);
	input.addEventListener(FPTextFieldEvent.KEYBOARD_RETURN, textEventHandler);
}


function textEventHandler(event:FPTextInputEvent):void
{
	switch (event.type) {
		case FPTextInputEvent.EDITING_END:
			label.text = event.text;
			break;
		case FPTextFieldEvent.KEYBOARD_RETURN:
			textField.shouldEndEditing = true;
			textField.endEditing();
			break;
	}
	//
	if (event.currentTarget == textArea) {
		var rows:int = Math.round( (textArea.contentSize.height - textArea.textContainerInset.top - textArea.textContainerInset.bottom) / textArea.fontInfo.lineHeight);
		trace('rows:', rows);
	}
}
```