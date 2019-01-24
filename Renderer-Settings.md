# Renderer Settings are some specific settings you can pass the the renderer instance.

## preserveAspectRatio
for svg and canvas renderer it simulates the behavior of the preserveAspectRatio property on svgs.
https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/preserveAspectRatio
```js
var animation = bodymovin.loadAnimation({
  ...
  rendererSettings: {
  	preserveAspectRatio: 'xMidYMid meet'
  }
})
```

## progressiveLoad 
if set to true, the svg renderer will add rendering elements to the svg markup progressively instead of all at the beginning.  
Useful if you have a very long animation and the initial loading is slow.  

## context
for the canvas renderer, if you want to pass a shared canvas context.

## clearCanvas
if set to false, canvas will not be erased between frames. Useful when the canvas context is shared with the rest of the application

## className
will add a class to the root element of the animation.  
Useful for styling via CSS or referencing via Javascript.

