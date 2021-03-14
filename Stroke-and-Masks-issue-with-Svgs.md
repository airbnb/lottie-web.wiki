Sometimes strokes are cut when combined with masks.
This is related to the way svgs calculate the masked surface of paths.  

When this happens a workaround is adding a group with a rectangle and a transparent fill on the masked layer.  

Here is an example of the layer in after states.
![stroke_mask_problem](https://user-images.githubusercontent.com/11096607/111055923-b25ec880-8448-11eb-97ee-63fc0abe81b8.jpg)

This is how it usually looks on the browser  
![stroke_mask_browser](https://user-images.githubusercontent.com/11096607/111055921-b1c63200-8448-11eb-8f0e-c0f0426a5309.jpg)

And this is an example of how it can be fixed.
![stroke_mask_fix](https://user-images.githubusercontent.com/11096607/111055922-b25ec880-8448-11eb-8bcd-91877c8dd87d.jpg)
Notice: 
- the opacity set to `0%` on the fill applied to the rectangle.
- the rectangle surface covers the full surface of the stroke.