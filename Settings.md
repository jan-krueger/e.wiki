### Settings

You can tweak several settings to let the engine act the way you want it to. 

---------
| Name | Description | Method | Default |
| :--: | :---------: | :----- | :------ |
| Name | Defines the name of the application. | `Settings#getName()` | `e - 1.6021` | 
| Version | Defines the version of the application. | `Settings#getVersion` | `1.0.0-1n` |
| Delta Unit | Defines the time-unite that is used to provide the delta time to various method | `Settings#getDeltaUnit()` | `TimeUnit.MILLISECONDS` |
| Frame Dimension | Defines the size of the frame in pixel. | `Settings#getFrameDimension()` | `1280x720` |
| Window Dimension | Defines the size of the window displaying the frames. | `Settings#getWindowDimension()` | `Settings#getFrameDimension()` |
| Fix Aspect Ratio | Defines whether the engine should fix the aspect ratio if the frame dimension doesn't match the frame dimension or not. | `Setting#fixAspectRatio()` | `false` |
| FPS | Defines the max amount of possible frames per second. | `Settings#getTargetFPS()` | `25` |
| Ticks | Defines the amount of updates the update loop should perform on all Game Components. | `Settings#getTargetTicks()` | `64` |
| Log Capacity | The max amount of internal log entries to keep. | `Settings#getLogCapacity()` | `1024` |
| Layers | Defines the amount of layers the engine provides to draw on. | `Settings#getAmountOfLayers()` | `1` |
| Decorated | Defines if the window should be decorated (buttons to close, minimize etc.) or not. | `Settings#isDecorated()` | `false` |
| Resizable | Defines if the screen is resizable by the user. | `Settings#isResizable()` | `false` |
| Parallelizing Update | Defines if the update-loop should run updates parallelized. | `Settings#isParallelizingUpdate()` | `false` |
| OpenGL | Defines if the engine should use OpenGL to render the scene. | `Settings#useOpenGL()` | `false` |
| Rendering Hints | Defines RenderingHints used by the renderer to draw the frames. | `Settings#getRenderingHints()` | `empty HashMap` |
| Debugging | Defines if the engine is in debug mode or not. | `Settings#isDebugging()` | `true` |
| Debug Information | Defines what information the engine should collect and show in debug mode. | `Settings#getDebugInformation()` | `All DebugDisplay values` |