PDF-Frame-vue supports wide range of configurations for PDF and Canvas requirements.

## PDF configurations:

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
height: <number>.  // Height of the PDF in pixel
width: <number>.  // Width of the PDF in pixel
```

Config object supports the following attributes. These configurations are applied across all PDF pages.
```Javascript
config: {
	margin: <number>. // Page margin in pixel
	margins: {
		top: <number>. // Page top margin in pixel
		bottom: <number>. // Page bottom margin in pixel
		left: <number>. // Page left margin in pixel
		right: <number>. // Page right margin in pixel
	}
	defaultFont: <string>. //default font
	fontRegister: {
		fontName: <font Path> 
	}
    }
```

Setting Metadata to the PDF. 
```Javascript
info: {
	title: <string>.  // Title of the PDF document
	author: <string>.  // Author of the PDF document
	subject: <string>. // Subject of the PDF
	keywords: <string>. // PDF keywords
	creationDate: <string>. // Creation Date Time
    }
```

Enabling encryption to the PDF document.
```Javascript
encryption: {
	userPassword: <string>
    }
```

## Canvas configurations:

```Javascript
<pdfFrame 
       type="pdf" 
       width="595"  // Optional. if not set, parent height, and width will be considered.
       height="841" // Optional. if not set, parent height, and width will be considered.
       :config="{}" 
>
```
