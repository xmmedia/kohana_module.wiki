Forces only numbers on inputs, by default with class `numeric`

```js
(function($) {
	// Any fields this is added to will not allow most non numeric values
	$.fn.numeric = function() {
		this.keypress(function(e) {
			var key = e.charCode ? e.charCode : e.keyCode ? e.keyCode : 0;
			if (e.ctrlKey || e.altKey // ctrl or alt key has been pressed
				|| (key >= 48 && key <= 57) // numbers
				|| key == 9 // tab
				|| key == 39 // right, also single quote
				|| key == 37 // left, also percent "%"
				|| key == 35 // end, also hash "#"
				|| key == 36 // home, also dollar symbol "$"
				|| key == 8 // backspace
				|| key == 46 // delete, also period "."
				|| key == 13 // enter
				|| key == 45 // dash "-"
				|| key == 43) { // plus "+"
					return true;
			}

			return false;
		});
	};
})(jQuery);
```

```js
$(function() {
	$('.numeric').numeric();
});
```