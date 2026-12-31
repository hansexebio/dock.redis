# Redis

## Levantar

```bash
docker compose --env-file .env.dev up -d    # dev
docker compose --env-file .env.prod up -d   # prod
```

En el servidor, copia `.env.prod` como `.env`, **cambia `REDIS_PASSWORD`** y usa solo `docker compose up -d`.
`.env.dev` y `.env.prod` se suben a Git: no pongas ahí contraseñas reales, solo en `.env`.
Los comandos de abajo usan los nombres de prod (`cache-prod`, `nexus`). Si los cambias en el `.env`, ajústalos.

Conexión: `redis://USUARIO:CONTRASEÑA@IP:PUERTO`

## Preparar el servidor (una vez, solo Linux)

Evita fallos al guardar en disco con poca memoria libre:

```bash
echo 'vm.overcommit_memory = 1' | sudo tee /etc/sysctl.d/99-redis.conf && sudo sysctl --system
```

## Auditoría

```bash
docker logs --tail 100 cache-prod                            # arranques y errores
docker exec cache-prod redis-cli --user nexus acl log 10     # accesos fallidos o denegados
docker exec cache-prod redis-cli --user nexus client list    # quién está conectado
docker exec cache-prod redis-cli --user nexus slowlog get 10 # comandos lentos
docker exec cache-prod redis-cli --user nexus info stats     # si evicted_keys sube mucho, falta memoria
```

`acl log` y `slowlog` se pierden al reiniciar.
