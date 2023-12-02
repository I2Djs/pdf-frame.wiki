PDF-Frame-vue supports wide range of configurations for PDF and Canvas requirements.

PDF configurations:

```Javascript
<pdfFrame 
       type="pdf" 
       width="595" 
       height="841" 
       :config="{}"
       :info="{}"
       :encryption= "{}"  >
```

```Javascript
height: <number>
width: <number>
config:
	margin: <number>
	margins: {
		top: <number>
		bottom: <number>
		left: <number>
		right: <number>
	}
	defaultFont: <string>
	fontRegister: {
		fontName: <font Path>
	}
info:
	title: <string>
	author: <string>
	subject: <string>
	keywords: <string>
	creationDate: <string>
encryption:
	userPassword: <string>

```