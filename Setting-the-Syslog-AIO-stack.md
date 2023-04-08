1. Download the code from this repository and extract it into an empty directory.
```
wget https://github.com/lux4rd0/grafana-loki-syslog-aio/archive/main.zip
unzip main.zip
cd grafana-loki-syslog-aio-main
```

2. Download the docker-compose yaml files from this repository.

3. From that directory, run the docker-compose command:
```
docker-compose -f ./docker-compose-with-generator.yml up -d
```
This is setup the full stack: `Grafana, Loki with s3/MinIO, Promtail, syslog-ng, Prometheus, cAdvisor, node-exporter` with a syslog generator.

4. Login to Grafana Dashboard

Once all of the docker containers are started up, point your Web browser to the Grafana page, typically `http://hostname:3000/` - with hostname being the name of the server you ran the `docker-compose up -d` command on. The "Loki Syslog AIO - Overview" dashboard is defaulted without having to log in.

