 * use git push --force-with-lease 
```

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
* if code is queued using $evalAsync from a directive, it should run after the DOM has been manipulated by Angular, but before the browser renders
* if code is queued using $evalAsync from a controller, it should run before the DOM has been manipulated by Angular (and before the browser renders) -- rarely do you want this
* if code is queued using $timeout, it should run after the DOM has been manipulated by Angular, and after the browser renders (which may cause flicker in some cases)

*** 
* $timeout(callback) will wait until the current digest cycle (if any) is done, then execute the callback, then run at the end a full $apply.
* $timeout(callback, delay, false) will do the same (with an optional delay before executing the callback), but will not fire an $apply (third argument) which saves performances if you didn't modify your Angular model ($scope).
* $scope.$apply(callback) invokes, among other things, $rootScope.$digest, which means it will redigest the root scope of the application and all of its children, even if you're within an isolated scope.
* $scope.$digest() will simply sync its model to the view, but will not digest its parents scope, which can save a lot of performances when working on an isolated part of your HTML with an isolated scope (from a directive mostly). $digest does not take a callback: you execute the code, then digest.
* $scope.$evalAsync(callback) has been introduced with angularjs 1.2, and will probably solve most of your troubles. Please refer to the last paragraph to learn more about it.

***
* better controller

```javascript

// InboxCtrl.js
function InboxCtrl(_messages) {
  this.messages = _messages;
}

InboxCtrl.$inject = ['_messages'];

InboxCtrl.resolve = {
  _messages: ['InboxService', function (InboxService) {
    return InboxService.getMessages();
  }]
}

angular
  .module('app')
  .controller('InboxCtrl', InboxCtrl);
```

***

* better $scope.watch 

```javascript

Object.defineProperty(
    $scope, 
    "accessorWrappedMyValue",            
    {
        get : function() { return $scope.myValue; },  
        set : function(newValue) { 
                  $scope.myValue = newValue; 
                  $scope.myDerivedValue = $scope.myValue * 2;
              },
        configurable: true
    }
);

```
Now all you need to do is reference accessorWrappedMyValue from ng-model like so:

```html
<input type="text" ng-model="accessorWrappedMyValue" />
```

***

add `min-width min-height` for SVG on Safari

***

Tool-tip doesn't require clicking to trigger
radio input navigation is triggered by arrow up and down

***

angular.copy(changes.user.currentValue); break up binding reference

***
The call method exists on all functions in Javascript. It allows you to call the function and in doing so set the value of this within that function.

function myFunc() {
    console.log(this);
}

myFunc.call(document.body);
In this example, this within myFunc will be document.body.

The first parameter of call is the value to be set as this; subsequent parameters are passed on to the function as normal parameters. So, in your example:

callback.call( value, i, value )
this is equivalent to

callback(i, value)
except that, within the callback, this is now also set to value.

***

:after cannot be added on input