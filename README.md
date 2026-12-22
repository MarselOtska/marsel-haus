# Marsel Haus

[Explore the live showroom](https://marselotska.github.io/marsel-haus/)

A standalone, interactive electric car showroom. Open [index.html](index.html) in a recent Chrome browser with an internet connection. No build or installation is required.

![Roofless Marsel Haus showroom with five selectable bays and live lighting controls](showroom.png)

Choose a numbered bay or its matching photo in the bottom navigation to walk there, or switch between 3D view, Walk and Plan. Use W/S, the arrow keys or the wheel to travel. Drag or use A/D to look around. Open Scene controls to change the lights, doors or car cover. Select a dot to inspect a car or option and add it to your spec. Escape dismisses open panels and returns to the model.

The workshop submission is a simulation. No order is sent and the spec resets on reload.

## Browser support

The scene requires WebGL. The tour streams its supplied photos and clips from Higgs and CloudFront. Animated travel uses WebCodecs, OffscreenCanvas and MP4Box.js 0.5.2 from unpkg in a worker. Reduced motion or unavailable decoding switches navigation to still photos. For browsers that restrict workers on local files, serve this folder with `python3 -m http.server 8000` and visit http://localhost:8000.

Archivo is embedded under the [SIL Open Font License](Archivo-OFL.txt).
