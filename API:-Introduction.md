Using vanilla JS only, you are not able to do everything. So if you want to use features like Bluetooth, you must include API before.

# Include API during project is being created
* Check `Include framework` checkbox
* Enter location of API file

API will be automatically included in every new HTML file from now

# Include API manualy
* Open CAAUHTML terminal
* Type in this command
```shell
genfiles --api --directory "/"
```
* This will generate caauhtml.api.js in root directory of project
* You need to include manually
```html
<script src="caauhtml.api.js"></script>
<link rel="stylesheet" href="caauhtml.api.css">
```