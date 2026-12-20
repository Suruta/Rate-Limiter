# Rate Limiter

Hello, world!

## Steps

```bash
cd /root/lab2
docker compose up -d lb limiter1 api redis
sleep 5
curl -si -H 'X-Client: me' localhost:8090/ | grep -E 'HTTP|X-RateLimit'
```

```bash
cd /root/lab2
CLIENT="blocked-demo-$(date +%s)"
./hammer.sh 30 "$CLIENT"
docker compose logs limiter1 | tail -15
curl -si -H "X-Client: $CLIENT" localhost:8090/ | grep -E 'HTTP|Retry-After'
```

```bash
cd /root/lab2
docker compose up -d limiter2
sleep 3
./hammer.sh
```

```bash
docker compose logs limiter1 | tail -5
docker compose logs limiter2 | tail -5
```

```bash
cd /root/lab2
docker compose up -d limiter1 limiter2
sleep 3
./hammer.sh
```

```bash
cd /root/lab2
docker compose stop redis
./hammer.sh
docker compose logs limiter1 | tail -5
```