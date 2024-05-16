Issue 1: The Grafana dashboard has been queried. 
Issue 2: After updating the grafana, the Loki was still missing. This has been approached.....
Issue 3: Docker-compose file has been updated to make it up to date. 

**Weekly update** \
Regarding the Loki implementation as a data source in Grafana in order to track logs and better understand possible misbehaviours, we followed the following steps:

- Download the last ZIP file containing the Loki binary from the official GitHub repo: https://github.com/grafana/loki/releases
- Unzip it on the Grafana droplet, make the Loki binary executable by running the following command: chmod +x loki-linux-amd64
- Create a configuration file 'loki-config.yaml'
```yaml
auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    address: 127.0.0.1
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
  chunk_idle_period: 3m
  chunk_retain_period: 1m

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /opt/loki/index
    cache_location: /opt/loki/index_cache
    shared_store: filesystem
  filesystem:
    directory: /opt/loki/chunks

compactor:
  working_directory: /opt/loki/compactor
  shared_store: filesystem

limits_config:
  enforce_metric_name: false
  reject_old_samples: true
  reject_old_samples_max_age: 168h
```

- This configuration file sets up Loki to run on a single node with minimal replication, stores log data and indexes on the filesystem, and sets some constraints on the data being ingested. It uses in-memory storage for the ring (which is suitable for our development setup) and the filesystem for storing log chunks and index data.
- Run Loki with this command: ./loki-linux-amd64 -config.file=loki-config.yaml
- Setup Loki as a service: sudo nano /etc/systemd/system/loki.service
- Configure Grafana to use Loki as a data source running on port 3100
- Configure our MiniTwit application to use Serilog to push logs to Loki: dotnet add package Serilog / dotnet add package Serilog.Sinks.Http
- Configure the appsettings.json to send logs to the correct Grafana Loki endpoint (ip:3001)
- Add relevant logs throughout the entire codebase where necessary to log important events, e.g.:
```csharp
_logger.LogWarning("User registration failed for {Username}. Errors: {ModelErrors}", model.username, string.Join(", ", modelErrors));
```