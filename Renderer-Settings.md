# Renderer Settings are some specific settings you can pass the the renderer instance.

## preserveAspectRatio
for svg and canvas renderer it simulates the behavior of the preserveAspectRatio property on svgs.
https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/preserveAspectRatio

## progressiveLoad 
if set to true, the svg renderer will add rendering elements to the svg markup progressively instead of all at the beginning.  
Useful if you have a very long animation and the initial loading is slow.

