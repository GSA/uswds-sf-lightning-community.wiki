**As of uswds v2.10.0**

Salesforce has a 5mb limit on static resources. As the size of the USWDS has grown, it is necessary to remove any files which may create bloat or are duplicative. Woff2 fonts were removed as greater cross-browser support exists for ttf and woff fonts. This will be reexamined over time.


```sh
zip -r uswds_2_x.zip CONTRIBUTING.md LICENSE.md README.md css/*.min.css* scss/ fonts/*/*.ttf fonts/*/*.woff img/ js/*.min.js*
```

Upload resulting .zip into Salesforce Static Resources, overwriting previous versions. 

|Field|Pattern|Example|
|-----|-------|-------|
|Name|{filename without .zip}|uswds_2_x|
|Description|uswds {full version number}<br>{link to USWDS version}|uswds v2.10.0<br>CSS Files<br>https://github.com/uswds/uswds/releases/tag/v2.10.0|
|Cache Control|n/a|Public|

 