# Known Problems & Limitations

### Component
#### bind
**Problem**: When specifying the attribute bindings in a @Component annotation, there seems to be a problem when the `->`notation is used for the `js.Dictionary`:
```scala
@Component(ComponentDef(
  selector = "foo",
  bind = js.Dictionary(
    "bar" -> "="  // may result in compile time error
  )))
class Foo
```
**Workaround**: Use tuple notation for the bind dictionary, i.e.
```scala
@Component(ComponentDef(
  selector = "foo",
  bind = js.Dictionary(
    ("bar","=")
  )))
class Foo
```
**affected Versions:** 0.2+


### ngRoute / ui-router
#### Controller
As of version 0.2, body scope `Controller`s cannot be used in state definitions for `ngRoute` or `ui-router` (see [#60](https://github.com/jokade/scalajs-angulate/issues/60)). Please use `ScopeController`s for routes instead.

**affected Versions:** 0.2+