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
### 3. Copy the binary:
```
sudo cp node_exporter-${NODE_VERSION}.linux-amd64/node_exporter /usr/local/bin/
```
### 4. Set permissions:
```
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```
5. verify:
```
node_exporter --version
```
6. Create Node Exporter service:
```
sudo nano /etc/systemd/system/node_exporter.service
```
```
[Unit]
Description=Prometheus Node Exporter
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple

ExecStart=/usr/local/bin/node_exporter

Restart=on-failure

[Install]
WantedBy=multi-user.target

```
Start the service:
```
sudo systemctl daemon-reload

sudo systemctl enable node_exporter

sudo systemctl start node_exporter
```
10. Verify:
    ```
    sudo systemctl status node_exporter
    ```
11. Check the metrics endpoint:
```
curl http://localhost:9100/metrics
```
### Connect all EC2 servers to Prometheus
Now return to the Monitoring EC2.

Check whether the target server is reachable:
```
curl http://TARGET1_PRIVATE_IP:9100/metrics
```
12.Validate Prometheus configuration:
```
sudo promtool check config /etc/prometheus/prometheus.yml
```
13. Restart Prometheus:
```
sudo systemctl restart prometheus
```
14. open prometheous.

http://MONITORING_PUBLIC_IP:9090/targets
