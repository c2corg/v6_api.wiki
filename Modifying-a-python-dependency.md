## How to add an API dependancy ?

As the environment is stored in the docker image, you will have to rebuild the image. Modify `requirements.txt`. Then

```bash
docker-compose down
docker-compose build api
docker-compose up
``` 
  
Hoora !