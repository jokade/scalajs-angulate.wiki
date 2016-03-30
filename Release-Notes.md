## Version 0.2.4 (30.03.16)
This release is for Scala.js 0.6.8+ and contains only internal changes required by this upgrade. No functional changes compared to 0.2.3.


## Version 0.2.3 (30.03.16)
This release is for Scala.js 0.6.3+ and provides some bug fixes and minor enhancements to façade traits:
* [#78](https://github.com/jokade/scalajs-angulate/issues/78): Add ngResource Support
* [#85 solved](https://github.com/jokade/scalajs-angulate/issues/85): Calling .future on HttpPromise results in compiler error
* [#88](https://github.com/jokade/scalajs-angulate/issues/88): Increased annotated function support from 5 parameters to 22 parameters


## Version 0.2.2 (03.08.15)
This release provides some bug fixes and minor enhancements to façade traits:
* [#69 solved](https://github.com/jokade/scalajs-angulate/issues/69): HttpDefaults: properties should be vars
* [#71 solved](https://github.com/jokade/scalajs-angulate/issues/71): TypeError on empty response from HTTP request
* [#72 solved](https://github.com/jokade/scalajs-angulate/issues/72): Directive: exception during instantiation due to wrong default value for restrict
* [#73 solved](https://github.com/jokade/scalajs-angulate/issues/73): Compile: remove apply() with JQuery params
* [#74 solved](https://github.com/jokade/scalajs-angulate/issues/74): Directive: correct signature of compile()
* `JQLite`: add property `length` and Angular extras (`JQLite` now extends `AugmentedJQ`)
* `$watch`: add param `objectEquality`
* `Scope`: correct signatures of `$eval` and `$evalAsync`

##  Version 0.2.1 (13.06.15)
This release provides some bug fixes and adds some more façade traits for angular services:
* [#53](https://github.com/jokade/scalajs-angulate/issues/53): façade trait for $animate
* [#54](https://github.com/jokade/scalajs-angulate/issues/54): complete façade for $http
* [#57 solved](https://github.com/jokade/scalajs-angulate/issues/57): defining 'restrict' in Directives with 'def' results in runtime error
* [#58](https://github.com/jokade/scalajs-angulate/issues/58): add façade for $httpProvider
* [#59](https://github.com/jokade/scalajs-angulate/issues/59): throw specific exception when angular.js is not loaded
* [#60 solved](https://github.com/jokade/scalajs-angulate/issues/60): body scope `Controller`s don't work with ngRoute and ui-router
* [#65](https://github.com/jokade/scalajs-angulate/issues/65): add façade for $cookies service (Angular 1.4+)
* [#67](https://github.com/jokade/scalajs-angulate/pull/67): add withCredentials flag to HttpDefaults


This release requires Scala.js 0.6.3+.

**sbt settings:**
```scala
libraryDependencies += "biz.enef" %%% "scalajs-angulate" % "0.2.1"
```


##  Version 0.2 (11.05.15)
This release contains many enhancements and changes to both, Angular.js facade traits and angulate-specific extensions. Starting with this release, angulate only supports Scala.js 0.6+.

**sbt settings:**
```scala
libraryDependencies += "biz.enef" %%% "scalajs-angulate" % "0.2"
```
### Major Changes and Enhancements
#### Base Package
To avoid confusion and simplifiy the API, the base package has been renamed from `biz.enef.angular` to __biz.enef.angulate__.

#### Support for Function Parameter DI
angulate 0.2 has generalized support for dependency injection of function arguments (see [#25](https://github.com/jokade/scalajs-angulate/issues/25)). When a scala function is passed to a parameter of type `AnnotatedFunction` it will be translated into an Angular.js inline DI array.

Example:
```scala
import biz.enef.angulate._

// façade trait for some Angular module
trait SomeAngularModule extends js.Object {
  // this version of foo() expects a js.Function as its argument;
  // function DI will probably not work due to minification
  def foo(bar: js.Function) : Unit = js.native

  // this version of foo() can be called with a Scala function (literal);
  // the function argument is translated into an Angular inline DI array,
  // so that dependency injection will work with minification
  def foo(bar: AnnotatedFunction) : Unit = js.native
}

val module = angular.module("someAngularModule").asInstanceOf[SomeAngularModule]

// the anonymous function is implicitly converted into an AnnotatedFunction
// which in turn will be translated into
// module.foo(["$location","$routeProvider",($location,$routeProvider) => ...])
module.foo( ($location: Location, $routeProvider: RouteProvider) => {
  /* ... */
})
```
#### Remove Support for @ExportToScope
Support for exporting the controller of a directive to the directive's scope via `@ExportToScope` has been dropped. Please check if Angular2-style components (see next section) are a viable replacement.

#### Angular2-style Components
angulate 0.2 comes with experimental support for [Angular2-style components](https://angular.io/docs/js/latest/guide/making-components.html) (see [#26](https://github.com/jokade/scalajs-angulate/issues/26)).
Components are directly tranlsated into an Angular 1.x directive + a corresponding controller.

Example:
```scala
@Component(ComponentDef(
  selector = "counter",  // component name (i.e. the HTML tag)
  templateUrl = "counter.html"  // URL of the HTML template to be used for this component
  bind = js.Dictionary(
   "init" -> "@"  // assign the value of the DOM attribute 'init' to the class property with the same name 
  )
))
class Counter {

  var count = 0

  def init = ???  // required to mark 'init' as a property with getter/setter

  // called with the value of the DOM attribute 'init'
  def init_=(s: String) = count = s.toInt

  def inc() = count += 1

  def dec() = count -= 1

}

val module = angulate.createModule("foo")
module.componentOf[Counter]
```
```html
<!-- counter.html -->
<div>
  {{count}}
  <button ng-click="inc()">+</button>
  <button ng-click="dec()">-</button>
</div>
```
```html
<!-- index.html -->
<counter init="42"/>
```

**Note:** Angular2 defines the `template` and `templateUrl` properties in a separate `@View` annotation. 

### Other Changes and Enhancements
* Extend `Directive` interface (see [this commit](https://github.com/jokade/scalajs-angulate/commit/01746790e5bbcbf3b4b88029b828a3f2edafd503))
* Add API for `$locationProvider` (trait `LocationProvider`)
* Replace macros in facade traits with macros defined on rich wrapper classes ([#23](https://github.com/jokade/scalajs-angulate/issues/23))

### Solved Issues
* [#29](https://github.com/jokade/scalajs-angulate/issues/29): correct handling of directive controllers
* [#37](https://github.com/jokade/scalajs-angulate/issues/37): allow defining required controllers in directives
* [#38](https://github.com/jokade/scalajs-angulate/issues/38): defs without parens not working
* [#44](https://github.com/jokade/scalajs-angulate/issues/44): `Location.search` should return `Location`
* [#45](https://github.com/jokade/scalajs-angulate/issues/45): missing `import scalajs.js` in AnnotatedFunction macro