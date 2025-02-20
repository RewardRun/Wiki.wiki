## Docker Dokumentation (Images aus Gitlab Registry)

### Docker Login:

```
docker login registry.mi.hdm-stuttgart.de
```

### Docker Images aus Registry ziehen:

```
docker pull registry.mi.hdm-stuttgart.de/nf056/rewardrun:backend
docker pull registry.mi.hdm-stuttgart.de/nf056/rewardrun:frontend
docker pull mongo:4.4.18
```

### Network erstellen:

```
docker network create rewardrun
```

### Images ausführen:

```
docker run -d --name mongodb --network rewardrun -p 27017:27017 mongo:4.4.18
docker run -d --name backend --network rewardrun -p 8080:8080 -e SPRING_PROFILES_ACTIVE=prod -e SPRING_DATA_MONGODB_URI=mongodb://mongodb:27017/rewardrun registry.mi.hdm-stuttgart.de/nf056/rewardrun:backend
docker run -d --name frontend --network rewardrun -p 8000:8000 registry.mi.hdm-stuttgart.de/nf056/rewardrun:frontend
```