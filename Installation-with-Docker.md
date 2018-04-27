First, install Docker:

[Windows](https://docs.docker.com/docker-for-windows/install/), [Mac](https://docs.docker.com/docker-for-mac/install/), [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/), [Other](https://docs.docker.com/install/)

Then, navigate to your base MyUW project directory and run the following commands:

    git fetch
    git checkout docker
    docker build -t myuw_web:latest && docker-compose up