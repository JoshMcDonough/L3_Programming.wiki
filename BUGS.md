Bug 1 = 
Some pipes are spawning on the bottom instead of pairing up on the top

bug 2 =
When screen small site sometimes mistakes spacebar for scrolling

This was fixed by adding a window.onkeydown = function(e) to stop it from happening