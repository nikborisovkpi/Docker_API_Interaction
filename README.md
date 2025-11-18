Start the titanic-service::
```
docker build -t titanic-service:latest .   

docker run -d --name titanic-service -p 500:5000 titanic-service:latest
```
---

Example of website built on microservices and API interaction
```
docker compose up -d 
```