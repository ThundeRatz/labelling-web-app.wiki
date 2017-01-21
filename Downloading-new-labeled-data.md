To download data that has been labeled:

1. Change to `labelling_web_app/scripts`.
2. `DATABASE_URL=<DATABASE> B2_DOWNLOAD_URL=<URL> ./download_new_labels.py`.

The new labels will be downloaded and converted to VOC format. Images will be saved in the `images` folder and VOC labels in the `voc-labels` folder. Use a VOC viewer (eg. [labelImg](https://github.com/ThundeRatz/labelling-web-app/wiki/Using-labelImg)) to check if they are correct.
