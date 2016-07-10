 * do not detect window size with `window.innerWidth/window.innerHeight`
use 
```javascript
.vw_vh_img {
    max-width: 90vw;
    max-height: 90vh;
}
```
*  Though a transclusion scope inherits from the directive's outer context, its parent actually points to the directive scope. It does not inherit from that scope. The reference is set up this way to ensure that the transclusion scope is properly destroyed when the directive scope is destroyed.