## Backend
- use the `git clone` command to clone the project
- Open Docker Desktop
- Direct to the project in the command line, and run `docker-compose up --build -d` (this may take a bit of time)
- Then, run `docker ps`, copy the ID of the backend image
- run `docker exec -it <back end image id> bash`
- run `python manage.py migrate`
The backend is ready

## Frontend
- In the terminal, direct to lvlgg_frontend directory
- run `npm install`