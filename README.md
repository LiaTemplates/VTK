<!--
author:   André Dietrich

email:    andre.dietrich@ovgu.de

version:  0.1.3

language: en

narrator: US English Female

logo:     https://kitware.github.io/vtk-js/logo.svg

comment:  A set of templates for VTK programming and visualization in LiaScript.

script:   dist/index.js

attribute: [vtk.js](https://kitware.github.io/vtk-js) by Kitware
           is licensed under [BSD-3-Clause](https://github.com/Kitware/vtk-js/blob/master/LICENSE)

@VTK.eval
<script>
document.getElementById("@0").innerHTML = "";
eval(`@'input`);
"LIA: stop"
</script>

<div id="@0" style="height: 500px"></div>

@end


@VTK.run
<script>
document.getElementById("@0").innerHTML = "";
eval(`@'1`);
"LIA: stop"
</script>

<div id="@0" style="height: 500px"></div>

@end


@VTK.loadIframe
<iframe style="width: 100%; height:460px;" src="https://kitware.github.io/vtk-js-datasets/apps/VolumeViewer.html?fileURL=@0"></iframe>

@end

@VTK.load: @VTK._load_(@uid,`@0`)

@VTK._load_
<script>
var vtkColorTransferFunction = vtk.Rendering.Core.vtkColorTransferFunction;
var vtkFullScreenRenderWindow = vtk.Rendering.Misc.vtkFullScreenRenderWindow;
var vtkHttpDataSetReader = vtk.IO.Core.vtkHttpDataSetReader;
var vtkPiecewiseFunction = vtk.Common.DataModel.vtkPiecewiseFunction;
var vtkVolume = vtk.Rendering.Core.vtkVolume;
var vtkVolumeMapper = vtk.Rendering.Core.vtkVolumeMapper;

var view = document.getElementById("vtk_@0");
view.innerHTML = "";
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: {
        height: '100%',
        overflow: 'hidden'
    },
    background: [0, 0, 0]
});

const renderer = fullScreenRenderer.getRenderer();
const renderWindow = fullScreenRenderer.getRenderWindow();

const reader = vtkHttpDataSetReader.newInstance();

const actor = vtkVolume.newInstance();
const mapper = vtkVolumeMapper.newInstance();
mapper.setSampleDistance(0.7);
actor.setMapper(mapper);

const ctfun = vtkColorTransferFunction.newInstance();
ctfun.addRGBPoint(200.0, 0.4, 0.2, 0.0);
ctfun.addRGBPoint(2000.0, 1.0, 1.0, 1.0);
const ofun = vtkPiecewiseFunction.newInstance();
ofun.addPoint(200.0, 0.0);
ofun.addPoint(1200.0, 0.5);
ofun.addPoint(3000.0, 0.8);
actor.getProperty().setRGBTransferFunction(0, ctfun);
actor.getProperty().setScalarOpacity(0, ofun);
actor.getProperty().setScalarOpacityUnitDistance(0, 4.5);
actor.getProperty().setInterpolationTypeToLinear();
actor.getProperty().setUseGradientOpacity(0, true);
actor.getProperty().setGradientOpacityMinimumValue(0, 15);
actor.getProperty().setGradientOpacityMinimumOpacity(0, 0.0);
actor.getProperty().setGradientOpacityMaximumValue(0, 100);
actor.getProperty().setGradientOpacityMaximumOpacity(0, 1.0);
actor.getProperty().setShade(true);
actor.getProperty().setAmbient(0.2);
actor.getProperty().setDiffuse(0.7);
actor.getProperty().setSpecular(0.3);
actor.getProperty().setSpecularPower(8.0);

mapper.setInputConnection(reader.getOutputPort());

reader
  .setUrl(
    '@'1',
    { fullPath: true, compression: 'zip', loadData: true }
  )
  .then(() => {
    renderer.addVolume(actor);
    renderer.resetCamera();
    renderer.getActiveCamera().zoom(1.5);
    renderer.getActiveCamera().elevation(70);
    renderer.updateLightsGeometryToFollowCamera();
    renderWindow.render();
    // the first frame after loading can stay empty on real GPUs; render again, as a click would
    requestAnimationFrame(() => renderWindow.render());
  });

</script>

<div id="vtk_@0" style="height: 500px"></div>

@end

-->

# VTK - Template

                                   --{{0}}--
This document defines some basic macros for applying
[vtk.js](https://kitware.github.io/vtk-js/examples/) (v38) in
[LiaScript](https://LiaScript.github.io), to make VTK programs in Markdown
executable and editable. The full `vtk` namespace is available globally.

__Try it on LiaScript:__

https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaTemplates/VTK/master/README.md

__See the project on Github:__

https://github.com/LiaTemplates/VTK

                                   --{{1}}--
There are three ways to use this template. The easiest way is to use the
`import` statement and the url of the raw text-file of a pinned version or of
the master branch. But you can also copy the required functionality directly
into the header of your Markdown document, see therefore the
[last slide](#9). And of course, you could also clone this project and change
it, as you wish.

                                     {{1}}
1. Load the macros via (pinned version or latest)

   `import: https://raw.githubusercontent.com/LiaTemplates/VTK/0.1.3/README.md`

   `import: https://raw.githubusercontent.com/LiaTemplates/VTK/master/README.md`

2. Copy the definitions into your Project

3. Clone this repository on GitHub, then rebuild the vtk.js bundle with

   `npm install && npm run build`


## `VTK.eval`

                                   --{{0}}--
Simply attach the macro `VTK.eval` to your Markdown code-block to make it
executable and editable. This macro requires only one parameter, the id of the
div, that is inserted to be the target for the viewer. You will have to use this
id in your script again, see line 1.

```js
var view = document.getElementById("view_cone");
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: {
        height: '100%',
        overflow: 'hidden'
    },
    background: [0, 0, 0]
});

var actor  = vtk.Rendering.Core.vtkActor.newInstance();
var mapper = vtk.Rendering.Core.vtkMapper.newInstance();
var cone   = vtk.Filters.Sources.vtkConeSource.newInstance();

actor.setMapper(mapper);
mapper.setInputConnection(cone.getOutputPort());

var renderer = fullScreenRenderer.getRenderer();
renderer.addActor(actor);
renderer.resetCamera();

var renderWindow = fullScreenRenderer.getRenderWindow();
renderWindow.render();
```
@VTK.eval(view_cone)

## `VTK.run`

                                   --{{0}}--
If you only want to execute your VTK script, you can use the macro `VTK.run`
with the block notation. Simply add it to the head of the of the code-block
together with the id of target div.

```js @VTK.run(view_cone_2)
var view = document.getElementById("view_cone_2");
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: {
        height: '100%',
        overflow: 'hidden'
    },
    background: [0, 0, 0]
});

var actor  = vtk.Rendering.Core.vtkActor.newInstance();
var mapper = vtk.Rendering.Core.vtkMapper.newInstance();
var cone   = vtk.Filters.Sources.vtkConeSource.newInstance();

actor.setMapper(mapper);
mapper.setInputConnection(cone.getOutputPort());

var renderer = fullScreenRenderer.getRenderer();
renderer.addActor(actor);
renderer.resetCamera();

var renderWindow = fullScreenRenderer.getRenderWindow();
renderWindow.render();
```

## `VTK.load`

> __Note:__ This might take a while, to load and render the vti data set within the browser.

@VTK.load(https://data.kitware.com/api/v1/file/58e665158d777f16d095fc2e/download)

## `VTK.loadIframe`


@VTK.loadIframe(https://kitware.github.io/vtk-js-datasets/data/vti/head-binary-zlib.vti)


## Example: Several Objects

                                   --{{0}}--
Every object in a scene is a pipeline of its own: a source creates the
geometry, a mapper turns it into graphics primitives and an actor places it in
the scene. Color, position and opacity are properties of the actor.

```js
var view = document.getElementById("view_objects");
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: { height: '100%', overflow: 'hidden' },
    background: [0.1, 0.1, 0.15]
});
var renderer = fullScreenRenderer.getRenderer();

function addObject(source, color, position, opacity) {
    var mapper = vtk.Rendering.Core.vtkMapper.newInstance();
    mapper.setInputConnection(source.getOutputPort());

    var actor = vtk.Rendering.Core.vtkActor.newInstance();
    actor.setMapper(mapper);
    actor.setPosition(...position);
    actor.getProperty().setColor(...color);
    actor.getProperty().setOpacity(opacity);
    renderer.addActor(actor);
}

var Sources = vtk.Filters.Sources;
addObject(Sources.vtkCubeSource.newInstance(), [0.9, 0.3, 0.3], [-2, 0, 0], 1.0);
addObject(Sources.vtkSphereSource.newInstance({ thetaResolution: 32, phiResolution: 32 }),
          [0.3, 0.8, 0.4], [0, 0, 0], 0.5);
addObject(Sources.vtkConeSource.newInstance({ resolution: 32 }), [0.3, 0.5, 0.9], [2, 0, 0], 1.0);

renderer.resetCamera();
renderer.getActiveCamera().zoom(0.8);
fullScreenRenderer.getRenderWindow().render();
```
@VTK.eval(view_objects)

## Example: Coloring by Scalars

                                   --{{0}}--
Filters sit between source and mapper. The calculator computes a new value for
every point, here its height (the y coordinate), and the mapper colors the
surface by it. Try another formula, for example `xyz[0] * xyz[1]`.

```js
var view = document.getElementById("view_height");
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: { height: '100%', overflow: 'hidden' },
    background: [0, 0, 0]
});

var FieldDataTypes = vtk.Common.DataModel.vtkDataSet.FieldDataTypes;

var sphere = vtk.Filters.Sources.vtkSphereSource.newInstance({ thetaResolution: 64, phiResolution: 64 });

// compute a scalar "height" (the y coordinate) for every point
var calculator = vtk.Filters.General.vtkCalculator.newInstance();
calculator.setInputConnection(sphere.getOutputPort());
calculator.setFormulaSimple(FieldDataTypes.POINT, [], 'height', (xyz) => xyz[1]);

var mapper = vtk.Rendering.Core.vtkMapper.newInstance();
mapper.setInputConnection(calculator.getOutputPort());
mapper.setScalarRange(-0.5, 0.5);

var actor = vtk.Rendering.Core.vtkActor.newInstance();
actor.setMapper(mapper);

var renderer = fullScreenRenderer.getRenderer();
renderer.addActor(actor);
renderer.resetCamera();
fullScreenRenderer.getRenderWindow().render();
```
@VTK.eval(view_height)

## Example: Glyphs

                                   --{{0}}--
A glyph mapper copies a small shape onto every point of a data set. Here a
cone is placed on each point of a sphere and turned along the surface normal.

```js
var view = document.getElementById("view_glyphs");
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: { height: '100%', overflow: 'hidden' },
    background: [0, 0, 0]
});

var sphere = vtk.Filters.Sources.vtkSphereSource.newInstance({ thetaResolution: 16, phiResolution: 16 });
var cone   = vtk.Filters.Sources.vtkConeSource.newInstance({ resolution: 12, height: 0.1, radius: 0.02 });

// place one cone on every sphere point, pointing along the surface normal
var mapper = vtk.Rendering.Core.vtkGlyph3DMapper.newInstance({ orientationArray: 'Normals' });
mapper.setInputConnection(sphere.getOutputPort(), 0);
mapper.setInputConnection(cone.getOutputPort(), 1);

var actor = vtk.Rendering.Core.vtkActor.newInstance();
actor.setMapper(mapper);
actor.getProperty().setColor(1.0, 0.8, 0.3);

var renderer = fullScreenRenderer.getRenderer();
renderer.addActor(actor);
renderer.resetCamera();
renderer.getActiveCamera().elevation(30);
fullScreenRenderer.getRenderWindow().render();
```
@VTK.eval(view_glyphs)


## Implementation

The vtk.js bundle is built with [Parcel](https://parceljs.org) from
`src/index.js` into `dist/index.js` (`npm install && npm run build`). If you
copy the macros, load the bundle via its absolute URL:

``` html
script:   https://raw.githubusercontent.com/LiaTemplates/VTK/0.1.3/dist/index.js

@VTK.eval
<script>
document.getElementById("@0").innerHTML = "";
eval(`@'input`);
"LIA: stop"
</script>

<div id="@0" style="height: 500px"></div>

@end


@VTK.run
<script>
document.getElementById("@0").innerHTML = "";
eval(`@'1`);
"LIA: stop"
</script>

<div id="@0" style="height: 500px"></div>

@end

@VTK.loadIframe
<iframe style="width: 100%; height:460px;" src="https://kitware.github.io/vtk-js-datasets/apps/VolumeViewer.html?fileURL=@0"></iframe>

@end

@VTK.load: @VTK._load_(@uid,`@0`)

@VTK._load_
<script>
var vtkColorTransferFunction = vtk.Rendering.Core.vtkColorTransferFunction;
var vtkFullScreenRenderWindow = vtk.Rendering.Misc.vtkFullScreenRenderWindow;
var vtkHttpDataSetReader = vtk.IO.Core.vtkHttpDataSetReader;
var vtkPiecewiseFunction = vtk.Common.DataModel.vtkPiecewiseFunction;
var vtkVolume = vtk.Rendering.Core.vtkVolume;
var vtkVolumeMapper = vtk.Rendering.Core.vtkVolumeMapper;

var view = document.getElementById("vtk_@0");
view.innerHTML = "";
var fullScreenRenderer = vtk.Rendering.Misc.vtkFullScreenRenderWindow.newInstance({
    rootContainer: view,
    containerStyle: {
        height: '100%',
        overflow: 'hidden'
    },
    background: [0, 0, 0]
});

const renderer = fullScreenRenderer.getRenderer();
const renderWindow = fullScreenRenderer.getRenderWindow();

const reader = vtkHttpDataSetReader.newInstance();

const actor = vtkVolume.newInstance();
const mapper = vtkVolumeMapper.newInstance();
mapper.setSampleDistance(0.7);
actor.setMapper(mapper);

const ctfun = vtkColorTransferFunction.newInstance();
ctfun.addRGBPoint(200.0, 0.4, 0.2, 0.0);
ctfun.addRGBPoint(2000.0, 1.0, 1.0, 1.0);
const ofun = vtkPiecewiseFunction.newInstance();
ofun.addPoint(200.0, 0.0);
ofun.addPoint(1200.0, 0.5);
ofun.addPoint(3000.0, 0.8);
actor.getProperty().setRGBTransferFunction(0, ctfun);
actor.getProperty().setScalarOpacity(0, ofun);
actor.getProperty().setScalarOpacityUnitDistance(0, 4.5);
actor.getProperty().setInterpolationTypeToLinear();
actor.getProperty().setUseGradientOpacity(0, true);
actor.getProperty().setGradientOpacityMinimumValue(0, 15);
actor.getProperty().setGradientOpacityMinimumOpacity(0, 0.0);
actor.getProperty().setGradientOpacityMaximumValue(0, 100);
actor.getProperty().setGradientOpacityMaximumOpacity(0, 1.0);
actor.getProperty().setShade(true);
actor.getProperty().setAmbient(0.2);
actor.getProperty().setDiffuse(0.7);
actor.getProperty().setSpecular(0.3);
actor.getProperty().setSpecularPower(8.0);

mapper.setInputConnection(reader.getOutputPort());

reader
  .setUrl(
    '@'1',
    { fullPath: true, compression: 'zip', loadData: true }
  )
  .then(() => {
    renderer.addVolume(actor);
    renderer.resetCamera();
    renderer.getActiveCamera().zoom(1.5);
    renderer.getActiveCamera().elevation(70);
    renderer.updateLightsGeometryToFollowCamera();
    renderWindow.render();
    // the first frame after loading can stay empty on real GPUs; render again, as a click would
    requestAnimationFrame(() => renderWindow.render());
  });

</script>

<div id="vtk_@0" style="height: 500px"></div>

@end
```
