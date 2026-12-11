# Birds of a Feather: play page

The built web game, published with GitHub Pages: https://nchicas05.github.io/boaf-play/

The iPhone version. On a PC or an iPad, play it on itch.io instead.

On the iPhone, open the page in Safari, tap Share, then **Add to Home Screen**. From the home screen it opens on its own, edge to edge, with no Safari bars.

This repository holds no source. To publish a build: add a line to BUILDS.md and push it, then make a release named build-... at that new commit (gh release create <tag> web.zip --target <sha>) with the Builds/WebGL folder zipped as web.zip. The workflow (.github/workflows/pages.yml) puts it on the page. Each release needs its own commit: Pages keeps serving the old build when two deploys share one.
