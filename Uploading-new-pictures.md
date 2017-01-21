1. **Have a reliable internet connection** to avoid upload errors.
2. Change to `labelling_web_app/scripts`.
3. `DATABASE_URL=<DATABASE> B2_ACCOUNT_ID=<ID> B2_ACCOUNT_KEY=<KEY> B2_BUCKET_ID=<BUCKET> ./upload_new_images.py <path to folder with images>`.

The process will upload images to B2 and add the newly created UUIDs to the `pending` table on the database