During of meeting's import are implemented the following changes in HTML

1. `<img>` tag is deleted if file is missing on server
2. all `<a name=Acadre>` tags are deleted
3. all empty `<p></p>` tags are replaced with `<br/>` 
4. all empty `<span>` and `<a>` tags deleted (in case of Acadre import)
5. all `<p>` and `<span>` tags containing nothing but a non-breaking space (`&nbsp;`) are replaced with `<br/>` 
6. all `<font>` `<i>` and `<u>` are stripped (= the tag itself is removed, while the content is preserved)

Also you can specify custom settings for Styling/formatting of HTML

## Custom settings for  Styling/formatting of HTML during meeting import

Go to the Configuration In the section "OS2dagsorden Setup" select 'OS2dagsorden Settings' and open "******General meeting import settings******" set
![General meeting import settings](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters.png)
### Delete tags from HTLM

If some tags need to be deleted from HTML during import, these tags should be added as coma-separated list into field "Striped HTML tags lists”. 

![Striped HTML tags](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters_striped_tags.png)

### Remove style attribute from HTML-tag
If you need remove inline style settings from  some HTML tags (attribute “style” in the tag) these tags should be added as coma-separated list into field " Filtered HTML tags lists” 

![Filter HTML tags](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_filters_filtered_tags.png)

### Replace multiple `&nbsp;` tags in HTML
If you need replace multiply  `&nbsp;` tags with some other tag, this tag should be added into field “Replace multiple `&nbsp;` tags with”. Fe.in case of example shown below this html `<p> example&nbsp;&nbsp;&nbsp;&nbspformat</p>` will be replaced with `<p> example&nbsp;format</p>`

![Multiple spaces](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_style_multipy_spaces.png)

### Link text length limitation 
If you need to set limit for link text length, you need Specify a max limit in chars, which a link can have in  field “Link (a href) limit”, characters that exceed the limits will be replaced with "..."
![Multiple spaces](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/OS2Dagsorden%20style%20filters/os2dagsorden-2.0_link_limit.png)


