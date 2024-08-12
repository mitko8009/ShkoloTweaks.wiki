Adding your themes to Shkolo is easy and simple with ShkoloTweaks.
Themes are written in CSS and have support for JavaScript.

# Adding Themes to ShkoloTweaks
1. Go to `/src/themes` and create your own folder with the name of the theme `e.g. midnight`.
2. In that folder, create `style.css` file
3. (OPTIONAL) Create `script.js` file to execute code on the page. 
`Note. This script will execute as a Content Script on the web page`
4. (OPTIONAL) Add icon file and rename it to `icon.*`. (Use any web compatible image format)
5. Go back and edit `/src/popup/popup.html` file. Copy the 22nd line and paste it underneath.