Welcome to the wcag-audit wiki!

# WCAG- Audit - Basi-Fit

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4bd1b2f8-193d-4ec0-9894-1b04832076b7/4d1ce078-f731-4978-bccc-94facd16c488/image.png)

Basic-fit lighthouse report on accessibility.

- The site has an overall score of 85% on accessibility.

### Best practices

- Basic-fit site does not implement an attribute called  “user-scalable”  in the meta tag <meta name="viewport">  and is set to no. This can be problematic as it can limit the user from zooming the site to properly see the contents of the page.

### Contrast

- Background and foreground images do not have sufficient contrast ration
- Low contrast text is very difficult to read for many potential users and this can limit the accessibility of the website.

### Names and labels

- Links do not have a distinguished name. links that have unique names can be easily focusable can increase the navigation speed of the keyboard users.

### Navigation

- Heading elements are not in a sequentially-descending order.
- Properly ordered heading improves the readability of the contents.

### Additional Items to manually check

- Interactive controls are keyboard focusable.  All interactive elements can be focused using tab button. except the searching bar. Its can not be opened using the space bar button.
- The page has a logical tab order. The site does not have the logical tab order. The tab jumps all around the page and sometimes it disappear from the viewport.
- User focus is directed to the new content added to the page. This is not the case on this site. the user focus is appears to be working incorrectly.
- Overflow contents is hidden in from assistive technologies.