To download or update the full dataset that has already been validated:  

1. Change to `labelling-web-app/scripts`.  
2. `DATABASE_URL=<DATABASE> B2_DOWNLOAD_URL=<URL> ./update_local_labels.py dir`, given that dir is the directory where the images and the labels should be saved.  

The new labels will be downloaded in the format used by darknet. Images will be saved in the `dir/images` folder and labels in the `dir/labels` folder.
