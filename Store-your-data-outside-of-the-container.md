It's likely desirable for ownCloud's data storage to be placed in a persistent storage location outside the docker container, on the host's file system for example. Let's imagine you wish to store your docker files in a folder `~/ocfiles` on the host's file system. Assuming you haven't changed the default data storage path during setup, then insert the following into the docker startup command (from step 2. above) between `run` and `--name`:  

    docker run [...] -v ~/ocfiles:/usr/share/webapps/owncloud/data [...]

UID 33 or GID 33 (the http user in the container image) must have r/w permissions for `~/ocfiles` on the host system. Generally, it's enough to do:

    chmod -R 770  ~/ocfiles; sudo chgrp -R 33  ~/ocfiles`

[Read this if you run into permissions issues in the container.](http://stackoverflow.com/questions/24288616/permission-denied-on-accessing-host-directory-in-docker)

## [Optional] Store your ownCloud configuration settings outside of the container
Similar to the above change, this allows the ownCloud config directory to be stored outside of the docker container.

    docker run [...] -v ~/occonfig:/etc/webapps/owncloud/config [...]
    chmod -R g+rw  ~/occonfig; sudo chgrp -R 33  ~/occonfig