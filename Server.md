# Nützliche Commands:

### Alle Container herunterfahren, neu bauen und starten:
```
 docker compose down --rmi all -v && docker-compose up --build -d
```

### Alle Container außer MongoDB herunterfahren, neu bauen und starten:
```
docker stop nginx_proxy RewardRun_c_f RewardRun_c_b && docker rm nginx_proxy RewardRun_c_f RewardRun_c_b && docker-compose up --build -d
```
