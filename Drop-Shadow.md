Creating a drop shadow on components is very straightforward. 

```
.myfiziq-view-with-drop-shadow {
	/* UIView */
	layer.shadowColor: @mfzProfileViewSDKColor;
	layer.shadowOpacity: 1.0;
	layer.shadowRadius: 20.0;
}
```

Note the use of `layer` before the declaration of the shadow properties. 
  
One small tip to keep in mind - the Figma color for `shadowColor` often appears more vibrant so in order to match the style of the opacity (alpha) there's a strong element of _guestimation_ involved. This is because the Figma design is for drawing a UIBezierPath and rasterising which we can not implement using CSS. 

A further not to keep in mind is that changing app color themes will reflect the layer in the original them until the app is closed and reopened. This is a flaw InterfaCSS with shared color properties. To avoid this, do not use system colors - define custom colors inside of the the class style declaration. eg:

This:

```
layer.shadowColor: @mfzProfileViewSDKColor;
```

Becomes this:

```
layer.shadowColor: rgba(0, 0, 0, 0.1);
```