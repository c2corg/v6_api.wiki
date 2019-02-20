## How to add an API dependancy ?

As the environment is stored in the docker image, you wan't be able to simply add a line in `requirements.txt` to make things works.

Let say you are working on *awesome-feature* branch, and you need *awesome-library*. Follow these steps : 

1. Create a new branch from master, and call it *awesome-feature-requirement*
2. in this branch, add a line in `requirements.txt`, with `awesome-library=1.0.0` (1.0.0 is the version you need).
3. commit this branch. Travis will launch the build process, **including a specific docker-image**.
4. Have a coffee (Wait for the end of Travis process)
5. Go back to your *awesome-feature* branch
6. and modify `docker-compose.yml` file, and set image name to `docker.io/c2corg/v6_api:awesome-feature-requirement`
7. last step, you must download this image : 
  ```bash
  docker-compose kill v6_api
  docker-compose rm v6_api  
  docker-compose pull  
  docker-compose up
  ``` 
  
Hoora !