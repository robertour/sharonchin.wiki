1. Make sure that the directories and files have the right permissions. In `wp-content/themes` folder:

- for directories: `find sharonchin -type d -print0 | xargs -0 chmod 0755`
- for files: `find sharonchin -type f -print0 | xargs -0 chmod 0644`

2. Zip it (use `nautilus ./`)

3. Upload the zip

4. Rename the current `sharonchin` folder in the server to `sharonchin_old`

5. Unzip it in the folder

6. Test

7. Delete zip and sharonchin_old folder