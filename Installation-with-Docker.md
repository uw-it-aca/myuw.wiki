First, install Docker:

[Windows](https://docs.docker.com/docker-for-windows/install/), [Mac](https://docs.docker.com/docker-for-mac/install/), [https://docs.docker.com/install/linux/docker-ce/ubuntu/](Ubuntu)

Other:
https://docs.docker.com/install/

Then, navigate to your base MyUW project directory and run the following commands:

    git fetch
    git checkout docker
    docker build -t myuw_web:latest && docker-compose up