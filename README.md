# Helmet Detection Online
Static browser application using ONNX Runtime Web 1.20.1 and the supplied Ultralytics model. No Flask server required.

Local test: open a terminal in this folder and run `python -m http.server 8000`, then visit http://localhost:8000. Internet access is required for the runtime CDN. Test an image, a video, and webcam permission. Counts are per frame. Video detection is live playback, not downloadable annotated video.

Deploy: create a public GitHub repository, push these files to main, then Settings > Pages > Deploy from a branch > main > / (root) > Save. Use git push rather than browser upload because the model exceeds 25 MB. Webcam requires HTTPS or localhost. Model and code will be public. Review the supplied model's AGPL-3.0 licensing and any training-data rights before publishing; retain applicable notices and provide corresponding source as required. Model metadata identifies Ultralytics AGPL-3.0. Browser inference speed varies by device.
