### Compiling a playlist and other management commands
You can run management commands, such as dump the database or compile the playlist, by using the management container, as specified in `docker-compose-manage.yaml`.

For instance, to compile a playlist:
`docker-compose -f docker-compose-manage.yaml run --rm manage ./manage.py compileplaylist path_to_sound_folder`

Other important management commands:
- Export experiment data to json: `./manage.py exportexperiment your_slug`
- Export how often sections have been played: `./manage.py exportplaycount playlist_id`
- Update translation strings in .po file: `./manage.py makemessages -l nl` or `./manage.py makemessages --all`
- Compile translations into binary .mo file: `./manage.py compilemessages`
- Create a superuser `./manage.py createsuperuser` (You will be prompted to enter username, email and password.)
