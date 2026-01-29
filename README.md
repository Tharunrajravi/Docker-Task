Docker on AWS EC2

tasks_performed:
  - Installed Docker on AWS EC2
  - Pulled Docker images and ran containers
  - Managed container lifecycle (start, stop, remove)
  - Created and mounted Docker volumes
  - Created and inspected a custom Docker network
  - Connected containers to a user-defined network

key_commands:
  - docker --version
  - docker images
  - docker ps -a
  - docker run -d -p 8001:80 --name web_container httpd
  - docker volume create myvolume
  - docker volume inspect myvolume
  - docker network create mynetwork
  - docker network inspect mynetwork
  - docker stop web_container
  - docker rm web_container
  - docker volume rm myvolume
