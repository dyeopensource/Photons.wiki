`java -jar photons.jar import <<sourceFolder>> <<targetFolder>> extension`

Photons checks the source folder (including subfolders) for files with <extension> (case insensitive). It makes a copy of the file in the target folder in a subfolder year/month/day with the same file name as in the source path. If a file with the same name in the same folder exists, the the new file is renamed by adding a (sequence number) at the end of the file name, before the extension. File data (length, hash, original file name with path) is stored in a SQLite database in the target folder which also stores the action log file. File duplication is avoided by length and hash check. File groups and the association of files with groups are also stored in the database.

Example:

`java -jar photons.jar import "g:\backup\20150112-3" "L:\jpg-import" jpg`