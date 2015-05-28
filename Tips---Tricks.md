##### Use `js.UndefOr[T]` for `var`s bound to input fields
```html
<div ng-controller="FooCtrl as ctrl">
  <input type="text" ng-model="ctrl.foo">
</div>
```
```scala
FooCtrl extends Controller {
  var foo: UndefOr[String] = ""
}
```
Otherwise, an exception might be thrown when the input field is cleared. 