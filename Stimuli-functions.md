> [!NOTE]
> In some cases, stimuli need to return certain values (e.g. the color chosen by the user in the color picker). In order to read these values, these results are written to an attribute of the window object. Which attribute this is depends on the trial and is noted in the documentation of each trial. Values can then be accessed like this, for example:
> ```typescript
> on_finish: (data: HtmlKeyboardResponseTrialData) => {
>       console.log(window["color_picker__result"]);
>     },
> ```


Certain experiments can also "listen" to the value of another experiment. For example, the Colored Graphic can change its color as soon as the user picks a color in the color picker. For this, the Colored Graphic trial takes a `listenLocation` argument, where the name of the window attribute can be provided. 

A complete example for this is the `color-picker-with-graphic` example experiment.



### Stimuli functions

#### Circle of Squares
![Screenshot of stimulus](https://github.com/coglabuzh/online-exps/blob/main/doc_assets/image.png)

Generates a number of squares laid out in a circle. Text or HTML can be placed inside the circle. If the user clicks on a square, its index (starting from 0) is written to `window.circle_of_squares__result`.

#### Colored Graphic

![Screenshot of stimulus](https://github.com/coglabuzh/online-exps/blob/main/doc_assets/image-3.png)

Takes a link to an svg file (in the `assets` folder of the experiment) and a color, then displays the SVG file in the specified color. The black areas of the original SVG file get colored in the specified color, e.g. this file is the source file of the screenshot above:

![Source SVG file](https://github.com/coglabuzh/online-exps/blob/main/doc_assets/image-1.png)

The stimulus can change color according to the `listenLocation`.

#### Color Picker

![Screenshot of stimulus](https://github.com/coglabuzh/online-exps/blob/main/doc_assets/image-2.png)

Generates a color picker. The user can select any color through clicking on a certain position of the color wheel. An HTML string can be provided that should be rendered in the center of the color wheel can be provided. In the screenshot above, it is the Colored Graphic stimulus. The chosen color is written to `window.color_picker__result`.
