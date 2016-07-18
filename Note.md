 * do not detect window size with `window.innerWidth/window.innerHeight`
use 
```css
.vw_vh_img {
    max-width: 90vw;
    max-height: 90vh;
}
```

***

*  Though a transclusion scope inherits from the directive's outer context, its parent actually points to the directive scope. It does not inherit from that scope. The reference is set up this way to ensure that the transclusion scope is properly destroyed when the directive scope is destroyed.

***

* $scope.$destroy()

  * When $scope.$destroy() is executed it will remove all listeners registered via $on on that $scope.

  * It will not remove DOM elements or any attached event handlers of the second kind.

  * This means that calling $scope.$destroy() manually from example within a directive's link function will not remove a handler attached via for example element.on, nor the DOM element itself.

* element.remove()

  * Note that remove is a jqLite method (or a jQuery method if jQuery is loaded before AngularjS) and is not available on a standard DOM Element Object.

  * When element.remove() is executed that element and all of its children will be removed from the DOM together will all event handlers attached via for example element.on.

  * It will not destroy the $scope associated with the element.

***
 * Best Practice: Always provide a cloneFn (clone attach function) when you call a transclude function since you then get a fresh clone of the original DOM and also have access to the new transclusion scope.

*** 
```html
<li ng-hide="day.length > 0">
    No sessions on this day.
</li>
```

***

* $timeout and $http triggers the digest cycle differently? An ng-click runs $scope.$$phase = $apply during the ng-click method. $http runs $scope.$$phase = $digest during the callback and $timeout actually has $scope.$$phase = null.