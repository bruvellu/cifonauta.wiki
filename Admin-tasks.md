Describes the general procedure for uploading new media to the Cifonauta database. Follow the steps.

Create unique_names dump.

`some manage.py command.`

1. Add new media files to the "oficial" directory. The directories are organized by Author/Taxa/Species.
2. Run linking.py. The script will create symbolic links for all the files in "oficial" to the directory "linked_media". All the subsequent procedures is done at the "linked_media" folder. `python linking.py`
3. Run handle_ids.py. The script will create unique names for the new files after checking with the latest dump file of unique names. `python handle_ids.py`
4. Run manage.py cifonauta. `./manage.py cifonauta`

Rebuild index
`./manage.py rebuild_index -v 2 -b 100`

If something fails check if tags have non-empty values
