# Enable Custom HTML Code inside Markdown Page  
Because of [Goldmark Renderer strips the custom HTML code on Markdown pages](https://stackoverflow.com/a/61292855), this wouldn't work without insane hacks  

You have to enable the unsafe flag on your site configuration

config.yml:
`markup:  
  goldmark:  
    renderer:  
      unsafe: true`  
config.toml:
`[markup.goldmark.renderer]
  unsafe = true`

[You can use ``{{< html >}}`` shortcode as alternative](https://github.com/dplayz/codenamecore/wiki/Features-In-Depth#custom-html-on-markdown-file)