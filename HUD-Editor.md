# Low Hassle HUD Design!
The HUD Editor allows you to arrange and edit text and image UI elements and export them to the engine to be displayed as the player's Heads Up Display at runtime.
# Creating Elements
To create an element on the HUD, simply select the type (text or image) from the Element Type dropdown, enter a name for the element in the Element Name box, populate it with data using the appropriate box that appears, and click the Create Element button. 
- For a text element, this means entering whatever text you like in the Element Text box.
- For an image element, this means clicking the Image Filepath box and selecting your desired image from your file system.
<p>Supported image file types are .png/.PNG, .jpg/.JPG/.jpeg/.JPEG, and .bmp/.BMP
For performance, we recommend not loading any images over 2MB.</p>
<h1>Editing Elements</h1>
There are many options for tinkering with elements, and more coming soon!
To move an element around in the HUD layout, just click and drag!
To edit values, click on the element you want to edit, use the controls to edit any values you wish to alter, and leave the original values in the fields for ones you wish to stay the same, then hit the Update Element button.
<h2>Values:</h2>
<ul><li>Name: This is the name of the element- it is used as its std::string key in the dictionary of UI elements in-engine, so this is what you'll use to access the element in-engine.</li></ul>
<h3>Text Element Values:</h3>
<ul>
<li>Text: This is the text shown by the element, edit it by typing in the text box.</li>
<li>Color: This is the font color of the element's text. Click on the swatch to open the color picker and decide on a color.</li>
<li>Size: This is the font size of the element's text, in pixels. Use the control box's arrows to go up and down, or edit the value manually.</li>
<li>[Not yet implemented] Font: This is the font type to be used by the element's text. The font file must be present in the Fonts folder under the Assets directory of the engine.</li></ul>
<h3>Image Element Values:</h3>
<ul>
<li>Image: This is the file path for the image shown by the element, edit it by clicking the box and selecting a new valid image file.</li>
<li>Tint: This is the color that is applied as an overlay when rendering the image element in-engine. CLick the swatch and use the color picker to choose a color. The ability to preview this tint on the element in the editor will come in a future update.</li>
<li>Scale X,Y: These are the scaling values relative to 1,1 for the image horizontally and vertically. Use the arrows in the control boxes, or enter the values yourself. Uncheck the Lock Aspect Ratio box if you wish to squash or stretch the image.</li></ul>