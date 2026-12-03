Create Node Exporter user:
```
sudo useradd \
  --system \
  --no-create-home \
  --shell /usr/sbin/nologin \
  node_exporter

 ```
Download Node Exporter:
https://prometheus.io/download/?utm_source=chatgpt.com

```
cd /tmp

NODE_VERSION="1.9.1"

wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_VERSION}/node_exporter-${NODE_VERSION}.linux-amd64.tar.gz

tar -xvf node_exporter-${NODE_VERSION}.linux-amd64.tar.gz

```
