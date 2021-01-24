**As of uswds v2.10.0**

Salesforce has a 5mb limit on static resources. As the size of the USWDS has grown, it is necessary to break the single static resource file `uswds_2_x` into multiple parts. Four zip files are created as a result. Both minified and non-minified versions are included.

* uswds_2_x_css.zip
* uswds_2_x_fonts.zip
* uswds_2_x_img.zip
* uswds_2_x_js.zip

From terminal, run:
```sh
zip -r uswds_2_x_css.zip CONTRIBUTING.md LICENSE.md README.md css/ scss/
zip -r uswds_2_x_fonts.zip fonts/
zip -r uswds_2_x_img.zip img/
zip -r uswds_2_x_js.zip js/
```

Upload each .zip into Salesforce Static Resources, overwriting previous versions. 

|Field|Pattern|Example|
|-----|-------|-------|
|Name|{filename without .zip}|uswds_2_x_fonts|
|Description|uswds {full version number}<br>{type of files in .zip} <br>{link to USWDS version}|uswds v2.10.0<br>CSS Files<br>https://github.com/uswds/uswds/releases/tag/v2.10.0|
|Cache Control|n/a|Public|

 