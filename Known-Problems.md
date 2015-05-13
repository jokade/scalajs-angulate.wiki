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
**affected Versions:** 0.2