## Examples

### [Nicole Sullivan](http://www.stubbornella.org/content/2010/06/25/the-media-object-saves-hundreds-of-lines-of-code/)'s media object

`index.html`

```html
<div class="o-media">
  <a href="#" class="o-media__image">
    <img src="#" class="o-media__thumb" alt="Thumb" />
  </a>
  <!-- /.o-media__image -->

  <div class="o-media__body">
    Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et
    dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip 
    ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore 
    eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia 
    deserunt mollit anim id est laborum.
  </div>
  <!-- /.o-media__body -->
</div>
<!-- /.o-media -->
```

---

`app.scss`

```scss
@import "bower_components/sass-bem/bem";

// coding...
@include object('media') { // or o('media')
  margin: 10px;
  
  @include parse('&', 'e:body') { // or p('&', 'e:body')
    overflow:hidden;
    _overflow:visible;
    zoom:1;
  }
  
  @include element('image') { // or e('image')
    float:left;
    margin-right: 10px;
    
    @include at('rtl') { // .o-media--rtl .o-media__image
      float: right;
      margin-left: 10px;
      margin-right: 0;
    }
  }
    
  @include element('thumb') { // or e('thumb')
    display: block;
  }
}
```

---

`app.css`

```css
.o-media {
  margin: 10px;
}

.o-media,
.o-media__body {
  overflow: hidden;
  _overflow: visible;
  zoom: 1;
}

.o-media__image {
  float: left;
  margin-right: 10px;
}
  
.o-media--rtl .o-media__image {
  float: right;
  margin-left: 10px;
  margin-right: 0;
}

.o-media__thumb {
  display: block;
}
```

---

![Result](http://i.imgsafe.org/ecb22dd.png)

---

### [Wallace Erick](http://codepen.io/wallaceerick/pen/ojtal)'s tabs component

`index.html`

```html
<section class="c-tabs">
			
  <div class="c-tab">
    <input type="radio" class="c-tab__checker u-outskirt" name="tabs" id="tab_1" checked />

    <label class="c-tab__control" for="tab_1">Tab #1</label>
				
    <div class="c-tab__content">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Est ducimus dolor laboriosam voluptates dolores minus. Harum consequatur adipisci, id blanditiis deleniti officiis. Esse rerum accusantium eos similique consequatur, possimus, consequuntur fugiat nam nostrum harum tempore perferendis. Hic atque dicta veniam eligendi sequi optio alias, dolores id facilis vitae enim nostrum.</p>
    </div>
    <!-- /.c-tab__content -->
  </div>
  <!-- /.c-tab -->
			
  <div class="c-tab">
    <input type="radio" class="c-tab__checker u-outskirt" name="tabs" id="tab_2" />

    <label class="c-tab__control" for="tab_2">Tab #2</label>
				
    <div class="c-tab__content">
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Possimus nihil dignissimos sunt quas vero optio commodi quisquam. Quidem amet praesentium deleniti quos repudiandae nesciunt labore quis necessitatibus, cumque tenetur incidunt natus iusto reiciendis, distinctio voluptas non quasi est itaque, sit ipsa. Sequi, culpa laudantium corrupti excepturi hic? Id illum consectetur, accusamus in voluptate reiciendis vitae, cum quo eius iste, cupiditate.</p>
    </div>
    <!-- /.c-tab__content -->
  </div>
  <!-- /.c-tab -->

 </section>
```

---

`app.scss`

```scss
@import "bower_components/sass-bem/bem";

// coding...
@include component('tabs') { // or c('tabs')
  position: relative;
}

@include component('tab') { // or c('tab')
  float: left;

  @include element('control') { // or e('control')
    cursor: pointer;

    @include parse('ha') { // hover, active (shortcut)
      text-decoration: underline;
    }
  }

  @include element('content') { // or e('content')
    display: none;
    position: absolute;
    left: 0;
  }

  @include element('checker') { // or e('checker')

    @include checked { // &:checked

      @include with('control') { // & + .c-tab__control
        font-weight: bold;

        @include with('content') { // & + .c-tab__content
          display: block;
        }
      }
    }
  }
}

@include utility('outskirt') { // or u('outskirt')
  position: absolute;
  left: -9999px;
  top: -9999px;
}
```

---

`app.css`

```css
.c-tabs {
  position: relative;
}

.c-tab {
  float: left;
}

.c-tab__control {
  cursor: pointer;
}

.c-tab__control:hover,
.c-tab__control:active {
  text-decoration: underline;
}

.c-tab__content {
  display: none;
  position: absolute;
  left: 0;
}

.c-tab__checker:checked + .c-tab__control {
  font-weight: bold;
}

.c-tab__checker:checked + .c-tab__control + .c-tab__content {
  display: block;
}

.u-outskirt {
  position: absolute;
  left: -9999px;
  top: -9999px;
}
```

---

![Result](http://i.imgsafe.org/82eeb94.png)

---

### [Nicole Sullivan](https://github.com/stubbornella/oocss/wiki/Carousel-#accordion)'s accordion component

`index.html`

```html
<div class="c-accordion">
  <input type="checkbox" class="c-accordion__checker u-outskirt" name="accordion" id="accordion_1" checked />

  <label class="c-accordion__control" for="accordion_1">Lorem ipsum dolor sit amet.</label>

  <div class="c-accordion__content">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ipsam dolor reiciendis, qui ratione veniam aperiam impedit, officiis, numquam vitae itaque nemo facilis magni recusandae totam iste eius fuga sapiente iusto tempore. Esse quisquam tempora aperiam voluptas quaerat facilis architecto odit, assumenda rem quod, in consectetur, pariatur enim adipisci unde veniam sit natus minima placeat! Dolorum, in deleniti molestias totam quas odit officia dolore repudiandae necessitatibus asperiores odio inventore ab voluptatum possimus id laudantium ea, quidem nihil eum deserunt nulla. Illum.</p>
  </div>
  <!-- /.c-accordion__content -->
</div>
<!-- /.c-accordion -->

<div class="c-accordion">
  <input type="checkbox" class="c-accordion__checker u-outskirt" name="accordion" id="accordion_2" />

  <label class="c-accordion__control" for="accordion_2">Lorem ipsum dolor sit amet, consectetur.</label>

  <div class="c-accordion__content">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quibusdam aliquid corrupti, ea iusto nesciunt id voluptate dolor ullam maxime aspernatur dicta culpa ratione quae facere. Quisquam quidem officiis iusto impedit molestias asperiores laudantium atque nulla earum quibusdam. Voluptatum inventore officiis, amet excepturi earum non expedita eveniet assumenda autem eos pariatur labore hic nisi, dicta voluptas accusantium accusamus commodi. Nemo totam beatae quibusdam, quas error ad.</p>
  </div>
  <!-- /.c-accordion__content -->
</div>
<!-- /.c-accordion -->

<div class="c-accordion">
  <input type="checkbox" class="c-accordion__checker u-outskirt" name="accordion" id="accordion_3" />

  <label class="c-accordion__control" for="accordion_3">Lorem ipsum dolor sit.</label>

  <div class="c-accordion__content">
    <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Sed, quidem soluta laborum. Et illo ratione eos, eveniet tempora quibusdam non odio, accusamus perspiciatis, quaerat eius. Ullam a quibusdam veniam esse nulla voluptate omnis. Expedita dolorem exercitationem repellendus voluptatibus est quos unde nemo iure, perspiciatis quas nesciunt maxime molestias consequuntur eveniet! Explicabo adipisci consectetur inventore delectus hic accusamus facilis nam modi. Quisquam, nemo.</p>
  </div>
  <!-- /.c-accordion__content -->
</div>
<!-- /.c-accordion -->
```

---

`app.scss`

```scss
@import "bower_components/sass-bem/bem";

// coding...
@include component('accordion') { // or c('accordion')

  @include element('control') { // or e('control')
    cursor: pointer;

    @include parse('ha') { // or p('ha')
      text-decoration: underline;
    }
  }

  @include element('content') { // or e('content')
    display: none;
  }

  @include element('checker') { // or e('checker')

    @include checked { // &:checked

      @include with('control') { // & + .c-accordion__control
        font-weight: bold;

        @include with('content') { // & + .c-accordion__content
          display: block;
        }
      }
    }
  }
}

@include utility('outskirt') { // or u('outskirt')
  position: absolute;
  left: -9999px;
  top: -9999px;
}
```

---

`app.css`

```css
.c-accordion__control {
  cursor: pointer;
}

.c-accordion__control:hover,
.c-accordion__control:active {
    text-decoration: underline;
}

.c-accordion__content {
  display: none;
}

.c-accordion__checker:checked + .c-accordion__control {
  font-weight: bold;
}

.c-accordion__checker:checked + .c-accordion__control + .c-accordion__content {
  display: block;
}

.u-outskirt {
  position: absolute;
  left: -9999px;
  top: -9999px;
}
```

---

![Result](http://i.imgsafe.org/cfaaf85.png)

---

> More examples are coming soon...