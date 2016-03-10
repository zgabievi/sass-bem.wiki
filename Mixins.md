### Block mixin:

#### b(...) || block(...)

```scss
@include b(list) {
	list-style-type: disc;
}
```

> You can use `@include block(...) {...}` too

CSS Output:

```css
.list {
	list-style-type: disc;
}
```

---

### Element mixin:

#### e(...) || element(...)

```scss
@include b(list) {
	@include e(item) {
		padding: 0.5em 1em;
	}

	@include e(first second third) {
		color: green;
	}
}
```

> You can use `@include element(...) {...}` too

CSS Output:

```css
.list__item {
	padding: 0.5em 1em;
}

.list__first,
.list__second,
.list__third {
	color: green;
}
```

---

### Modifier mixin:

#### m(...) || modifier(...)

```scss
@include b(list) {
	@include m(ordered) {
		list-style-type: decimal;
	}

	@include m(alpha beta gamma) {
		color: orange;
	}
}
```

> You can use `@include modifier(...) {...}` too

CSS Output:

```css
.list--ordered {
	list-style-type: decimal;
}

.list--alpha,
.list--beta,
.list--gamma {
	color: orange;
}
```

---

### Relations

#### at(...)

```scss
@include b(list) {
	@include e(item) {
		@include at(ordered) {
			padding: 1em;
		}
	}
}
```

CSS Output:

```css
.list--ordered .list__item {
	padding: 1em;
}
```

----

#### duo()

```scss
@include b(list) {
	@include e(item) {
		@include duo {
			margin-left: 10px;
		}
	}
}
```

CSS Output:

```css
.list__item + .list__item {
	margin-left: 10px;
}
```

----

#### with(...)

```scss
@include b(list) {
	@include e(item) {
		@include with(element) {
			margin-left: 5px;
		}
	}
}
```

CSS Output:

```css
.list__item + .list__element {
	margin-left: 5px;
}
```

----

#### while(...)

```scss
@include b(list) {
	@include m(inline) {
		@include while(odered) {
			list-style-type: decimal;
		}
	}
}
```

CSS Output:

```css
.list--inline.list--odered {
	list-style-type: decimal;
}
```

----

### States

#### is(...)

```scss
a {
	@include is(active) {
		font-weight: bold;
	}
}
```

CSS Output:

```css
a.is-active {
	font-weight: bold;
}
```

---

#### has(...)

```scss
a {
	@include has(child) {
		margin-left: 5px;
	}
}
```

CSS Output:

```css
a.has-child {
	margin-left: 5px;
}
```

---

#### js(...)

```scss
div {
	@include js(target) {
		border: 1px dashed orange;
	}
}
```

CSS Output:

```css
div.js-target {
	border: 1px dashed orange;
}
```

---

#### hover()

```scss
a {
	@include hover {
		color: red;
	}
}
```

CSS Output:

```css
a:hover {
	color: red;
}
```

---

#### focus()

```scss
a {	
	@include focus {
		color: blue;
	}
}
```

CSS Output:

```css
a:focus {
	color: blue;
}
```

---

#### active()

```scss
a {		
	@include active {
		color: green;
	}
}
```

CSS Output:

```css
a:active {
	color: green;
}
```

---

#### checked()

```scss
input {		
	@include checked {
		display: block;
	}
}
```

CSS Output:

```css
input:checked {
	display: block;
}
```

---

#### disabled()

```scss
button {		
	@include disabled {
		opacity: 0.8;
	}
}
```

CSS Output:

```css
button[disabled] {
	opacity: 0.8;
}
```

---

#### readonly()

```scss
input {		
	@include readonly {
		border-color: #cecece;
	}
}
```

CSS Output:

```css
input[readonly] {
	border-color: #cecece;
}
```

---

#### editable() || contenteditable()

```scss
.box {		
	@include contenteditable {
		border-color: orange;
	}
}
```

CSS Output:

```css
.box[contenteditable="true"] {
	border-color: orange;
}
```

### Pseudo Elements

#### first()

```scss
a {
	@include first {
		color: orange;
	}
}
```

CSS Output:

```css
a:first-of-type {
	color: orange;
}
```

---

#### last()

```scss
a {
	@include last {
		color: blue;
	}
}
```

CSS Output:

```css
a:last-of-type {
	color: blue;
}
```

---

#### even()

```scss
a {
	@include even {
    	color: green;
    }
}
```

CSS Output:

```css
a:nth-child(even) {
	color: green;
}
```

---

#### odd()

```scss
a {
	@include odd {
		color: aqua;
	}
}
```

CSS Output:

```css
a:nth-child(odd) {
	color: aqua;
}
```

---

#### before()

```scss
a {
	@include before {
		color: orange;
	}
}
```

CSS Output:

```css
a:before {
	color: orange;
}
```

---

#### after()

```scss
a {
	@include after {
		color: sky;
	}
}
```

CSS Output:

```css
a:after {
	color: sky;
}
```

----

### Parse mixin:

#### parse(...)

```scss
@include b('block') {
	@include parse(':hover', 'm:hover', '[disabled]') {
		background: transparent;
	}
}
```

> In this example `:hover` will do `&:hover` and `m:hover` will find **mixin** with name "m" and pass "hover" as argument.

CSS Output:

```css
.block:hover, .block--hover, .block[disabled] {
	background: transparent;
}
```