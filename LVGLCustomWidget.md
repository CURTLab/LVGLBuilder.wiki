Custom widgets are an essential part of LVGL. As mentioned in the discussion [Adding custom widgets](https://github.com/CURTLab/LVGLBuilder/issues/1) a possibility for custom widgets should be added to the LVGLBuilder.

The idea is to have an optional `widgets.json` file in the base direction of the executable. Within this files widgets and their properties can be defined, which will be loaded on startup of the program. In the future, it would be optimal to define all widgets within this json file (therefore, it could be easier to adapt to changes of LVGL syntax and widgets).

Example of the json file:
```json
{
    "widgets": [
		{
			"name": "Image slider",
			"className": "lv_imgslider",
			"iconPath": "",
			"minSize": {"width": 100, "height": 35},
			"styles": [
				{"name": "LV_IMGSLIDER_STYLE_BG"}, 
				{"name": "LV_IMGSLIDER_STYLE_INDIC"}, 
				{"name": "LV_IMGSLIDER_STYLE_KNOB"}
				],
			"properties": [
				{"name": "LVGLPropertySliderImgBg"},
				{"name": "LVGLPropertySliderImgIndic"},
				{"name": "LVGLPropertySliderImgKnob"},
				{"name": "LVGLPropertyImgSliderValue"},
				{"name": "LVGLPropertyImgSliderRange"},
				{"name": "LVGLPropertyImgSliderOffset"},
			]
		}
    ]
}
```