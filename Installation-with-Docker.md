First, install Docker:

[Windows](https://docs.docker.com/docker-for-windows/install/), [Mac](https://docs.docker.com/docker-for-mac/install/), [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/), [Other](https://docs.docker.com/install/)

If you're on a Mac, you will need to run Docker.

If you're using Ubuntu, you'll need to be root.

If you're reinstalling with the same directory that previously had a docker build, you'll need to delete your project/ folder. Be sure to `git stash` any changes that you want to keep ahead of time that aren't committed. 

Navigate to the directory that you want your MyUW installation to reside within in terminal and run the following commands:

    git clone https://github.com/uw-it-aca/myuw
    cd myuw
    git checkout docker
    docker build -t myuw_web:latest . && id=$(docker create myuw_web) && docker cp $id:/app/project/ . && docker rm -v $id && docker-compose up


TODO:

Get a windows commandline equivalent of the bash script working.

Determine what to do with an existing project/ folder (rename old files? delete old files?).

Add a postgres database, memcached instance and multi-node app hosts and investigate performance hit.