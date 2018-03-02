Use this to **sync** folder content with other server. It deletes files from the server.

`rsync -azPR --no-owner --no-group --delete dir1/ dir2`

* Remove the `/` from `dir1` if you wanna copy the entire the folder.
* The `R` option keeps the filesystem structure. I use it inside a for loop.
* Remove `P` if you don't wanna see progress
* _WARNING_: --delete remove additional files in destination.
* More details in the references.

**Credits**
* [Digital ocean](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories-on-a-vps) for a simple refresh
* [Tecmint](https://www.tecmint.com/rsync-local-remote-file-synchronization-commands/) covers roguhly the same ocntent but includes a few perks.
* SO