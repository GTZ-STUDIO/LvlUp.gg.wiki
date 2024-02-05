# Backend Set Up
## Set up
Our container has 3 images for the backend: 
- Postgre's lastest version is binding at port 5432.
- Python django 4.2.0 is binding at port 8000
- pgadmin is binding at port 5050 for database visualization


## Steps
- Use `git clone` command to clone the project
- Download docker desktop from [Docker Desktop website](https://www.docker.com/products/docker-desktop/) and run it
- Direct to your project folder, in the command line use `docker-compose up --build -d` to build the docker container (at this point you should be able to see the `lvlgg_backend` container in your Docker Desktop)
- The container has a pgadmin image for visualizing the database. To use it, open the web browser, type in `localhost:5050`, with username: niexin01@hotmail.com, password: postgres
- On the left sidebar, you can open the dropdown menu and check the database schema.
- Once all is done, use the command `docker exec -it <your backend container id> bash` to use CLI in the docker container. You can get the container ID by running `docker ps` and finding the backend image ID.
- In the container CLI, run `python manage.py migrate` to create database tables according to our initial settings.py for the Django project.
- [Office Django tutorial](https://docs.djangoproject.com/en/4.2/intro/tutorial01/)
