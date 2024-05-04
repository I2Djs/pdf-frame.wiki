PDF-Frame provides a set of predefined elements to define geometrical shapes and content in an easy and intuitive way. Below are the list of primitive and abstract elements supported by pdf-frame.

## Table of Contents

- [pdfFrame Element](#pdfFrame-element)
- [Supported Elements](#supported-elements)
    - [i-page](#i-page)
    - [i-page-template](#i-page-template)
    - [i-rect](#i-rect)
    - [i-circle](#i-circle)
    - [i-line](#i-line)
    - [i-group](#i-group)
    - [i-path](#i-path)
    - [i-polygon](#i-polygon)
    - [i-polyline](#i-polyline)
    - [i-ellipse](#i-ellipse)
    - [i-text](#i-text)
    - [i-image](#i-image)
    - [i-linearGradient](#i-linearGradient)
    - [i-radialGradient](#i-radialGradient)
    - [i-animate](#i-animate)
    - [i-animatepath](#i-animatepath)

## <a name="pdfFrame-element"></a> pdfFrame Element

The pdfFrame is the main container element. It defines the output context and other configurations of the output context such as type, width, height, configurations, hooks:

For PDF: 
```html
<pdfFrame type="pdf" width="595" height="841" :config="{}" :info="{}" :encryption="{}" @on-ready="callback"  @on-update="callback" @on-resize="callback"></pdf-frame>
```

For Canvas: 
```html
<pdfFrame type="canvas" width="595"<optional> height="841"<optional> @on-ready="callback"  @on-update="callback" @on-resize="callback"></pdf-frame>
```

## <a name="supported-elements"></a> Supported Elements

### <a name="i-page">i-page</a> 
Denotes an individual page within the PDF. "p-template" specifies the template applied to the page.
```html
<i-page p-template="temp-1"></i-page>
```

### <a name="i-page-template">i-page-template</a> 
Define page styles and assign them to respective pages using the "p-template" attribute.
```html
<i-page-template id="temp-1"></i-page-template>
```

### <a name="i-rect">i-rect</a> 
Draws rectangles with attributes like position (x, y), width, height, and styling properties.
```html
<i-rect :x="0" :y="0" :width="595" :height="800" :style="{ fillStyle:'#ff0000' }" />
```

### <a name="i-circle">i-circle</a> 
Draws circles with attributes like cx, cy, and r for position, size, and style properties.
```html
<i-circle :cx="0" :cy="0" :r="50" :style="{ fillStyle:'#ff0000' }" />
```

### <a name="i-line">i-line</a> 
Draws lines with x1, y1, x2, y2 attributes for start and end points.
```html
<i-line :x1="0" :y1="0" :x2="50" :y2="50" :style="{ stroke:'#00ff00' }" />
```

### <a name="i-group">i-group</a> 
Groups other elements together for collective styling or transformation.
```html
<i-group id="group-1" :transform="{‘translate’: [100, 50]}" />
```

### <a name="i-path">i-path</a> 
Defines complex paths using commands and parameters in the d attribute.
```html
<i-path d="M0,0 L10,23Z" :style="{ fill:'#00ff00' }" />
```

### <a name="i-polygon">i-polygon</a> 
Creates polygons with multiple sides, defined by the points attribute.
```html
<i-polygon :points="[{x: 0, y:0},{x: 100, y:200},{x:200, y:300}]" :style="{ stroke:'#00ff00' }" />
```

### <a name="i-polyline">i-polyline</a> 
Creates polyline defined by the points attribute.
```html
<i-polyline :points="[{x: 0, y:0},{x: 100, y:200},{x:200, y:300}]" :style="{ stroke:'#00ff00' }" />
```

### <a name="i-ellipse">i-ellipse</a> 
Draws ellipses using cx, cy, rx, and ry attributes for center, horizontal radius, and vertical radius.
```html
<i-ellipse :cx="0" :cy="0" :rx="50" :ry="50" :style="{ fillStyle:'#ff0000' }" />
```

### <a name="i-text">i-text</a> 
Renders text using x, y, text attributes as per style format. Width attribute for wrapping text.
```html
<i-text :x="0" :y="60" :text="aboutText" :width="530" :style="{fill:'grad(grad1)',font: '25px Arial', align: 'center'}" class="text_123" />
```

### <a name="i-image">i-image</a> 
Renders images using x, y, width, height, and src attributes.
```html
<i-image src="src/assets/i2d-frame.svg" :width="200" :x="175" :y="0" />
```

## Color gradients
PDF frame supports linear or radial gradients akin to I2djs.

### <a name="i-linearGradient">i-linearGradient</a> 
Defines linear gradient fills.
```html
<i-linearGradient id="grad1" :x1="0" :y1="0" :x2="100" :y2="0" :colorStops="[{ color: '#FF7C80', offset:0, opacity: 1}, { color: '#0075F3', offset:100, opacity: 1}]" />
```

### <a name="i-radialGradient">i-radialGradient</a> 
Defines radiant gradient fills.
```html
<i-radialGradient id="grad1" :inerCircle="{x: 0, y: 0, r: 50}" :outerCircle="{x: 0, y: 0, r: 100}" :colorStops="[{ color: '#FF7C80', offset:0, opacity: 1}, { color: '#0075F3', offset:100, opacity: 1}]" />
```

## Animation Tags

### <a name="i-animate">i-animate</a>
To define attribute animation on the element.
```html
<i-animate
          :to="{ 
            height: 400,
            style:{
              fillStyle: 'hsl(' + ((Math.random() * 25 * 4) % 360) + ',100%,50%)',
            }
          }"
          ease= "easeInOutSin"
          :delay="1000"
          loop="100"
          direction= "alternate"
          :duration="1000"
        />
```

### <a name="i-animatePath">i-animatePath</a>
To define path animation on the path element.
```html
<i-animatePath
            :from="{
              d: 'M522.149671,254.139433 C522.041988,207.959016 521.986515'
            }"
            ease= "easeInOutSin"
            :loop="10"
            :delay="Math.random()*1000"
            :duration="10000"
          />
```
