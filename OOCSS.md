### Object mixin:

#### o(...) || object(...)

```scss
@include o(object) {
	display: object;
}
```

> You can use `@include object(...) {...}` too

CSS Output:

```css
.o-object {
	display: object;
}
```

---

### Component mixin:

#### c(...) || component(...)

```scss
@include c(component) {
	display: component;
}
```

> You can use `@include component(...) {...}` too

CSS Output:

```css
.c-component {
	display: component;
}
```

---

### Utility mixin:

#### u(...) || utility(...)

```scss
@include u(utility) {
	display: utility;
}
```

> You can use `@include utility(...) {...}` too

CSS Output:

```css
.u-utility {
	display: utility;
}
```

---

### Theme mixin:

#### t(...) || theme(...)

```scss
@include t(theme) {
	display: theme;
}
```

> You can use `@include theme(...) {...}` too

CSS Output:

```css
.t-theme {
	display: theme;
}
```

---

### Scope mixin:

#### s(...) || scope(...)

```scss
@include s(scope) {
	display: scope;
}
```

> You can use `@include scope(...) {...}` too

CSS Output:

```css
.s-scope {
	display: scope;
}
```

---

### Hack mixin:

#### _(...) || hack(...)

```scss
@include _(hack) {
	display: hack;
}
```

> You can use `@include hack(...) {...}` too

CSS Output:

```css
._hack {
	display: hack;
}
```

---

### QA mixin:

#### qa(...) || test(...)

```scss
@include qa(test) {
	display: test;
}
```

> You can use `@include test(...) {...}` too

CSS Output:

```css
.qa-test {
	display: test;
}
```

---

### State mixin:

#### is(...) || has(...) || js(...) || state(...)

```scss
@include is(state) {
	display: state;
}
```

> You can use `@include state(..., 'has') {...}` too

CSS Output:

```css
.is-state {
	display: state;
}
```