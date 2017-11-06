this method updates text on text layers.
# Requirements: 
- Animation must not be stopped or paused. If it is, it will update the value once resuming.
- If you're using glyphs, all glyphs for the new text must have been exported from AE.
- For now, you'll need to find the path of the text you want to update on your own. (Example in next section)

# Usage:
```javascript
anim.renderer.elements[0].updateDocumentData({t:'new text'},0);
````
It accepts two arguments:
- an object with the document data (currently the only updatable property is text 't', in the future more properties will be enabled, like fontSize, fontFamily)
- index of the text keyframe. If the text source is not keyframed, you can skip this argument. If not skipped and the source text is keyframed, it will update the current source.