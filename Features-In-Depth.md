This discusses features in-depth for further understanding on how these works  
**⚠️This wiki and project is an ongoing. This may change without notice.⚠️**

***
# Dynamic Content
This introduces way to hide contents and display it by adding a parameter to the Page URL.
Note: This does not completely hides the content from the document flow  

Usage: 

On Page:
`{{< dynamicContent ID >}} < Content Here > {{< /dynamicContent >}}`   
On URL:
`< Page URL Here>/?display< ID Here >`
 
**Partial Role:** To get the parameters for the shortcode's Javascript   
**Shortcode Role:** To get the contents inside shortcode and hide it until the parameter is met.

***

# Custom HTML on Markdown File
Because of [Goldmark Renderer strips the custom HTML code on Markdown pages](https://stackoverflow.com/a/61292855), this wouldn't work without insane hacks

[There's a Site Configuration Way to disable it.](https://github.com/dplayz/codenamecore/wiki/Setup#enable-custom-html-code-inside-markdown-page)

You can also add it under `{{< html >}}` shortcode  
Usage:  
On Page:  
`{{< html >}} < Custom HTML Code Here > {{< /html >}}`   

 