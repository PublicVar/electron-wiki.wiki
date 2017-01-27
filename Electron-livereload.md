To have the livereload with electron you can use Gulp and the package [electron-connect](https://www.npmjs.com/package/electron-connect)  
```javascript
'use strict';

var gulp = require('gulp');
var electron = require('electron-connect').server.create();

gulp.task('default', function () {

  // Start browser process
  electron.start();

  // Restart browser process
  gulp.watch('app.js', electron.restart);

  // Reload renderer process
  gulp.watch(['**/*.js', '**/*.html'], electron.reload);
});
```

**DO NOT FORGET** to add the listenning client in your script to reload the page.
```html
<html>
<body>
<!-- build:remove -->
<!-- Connect to server process -->
<script>require('electron-connect').client.create()</script> 
<!-- end:build -->
</body>
</html>
```
