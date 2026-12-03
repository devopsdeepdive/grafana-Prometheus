Install Grafana on Monitoring EC2
Now we have Prometheus collecting metrics. We need Grafana to display those metrics through dashboards.

Grafana OSS is free and open source.
Step 7.1: Install prerequisites

```
sudo apt-get install -y apt-transport-https wget gnupg
```

Step 7.2: Add Grafana repository

```
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/grafana.asc \
https://apt.grafana.com/gpg-full.key

sudo chmod 644 /etc/apt/keyrings/grafana.asc
```
Add repository:

```
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | \
sudo tee /etc/apt/sources.list.d/grafana.list
```
Step 7.3: Install Grafana
```
sudo apt update

sudo apt install grafana -y
```
Step 7.4: Start Grafana
```
sudo systemctl daemon-reload

sudo systemctl enable grafana-server

sudo systemctl start grafana-server
```
Check:
```
sudo systemctl status grafana-server
```
Step 7.5: Access Grafana GUI
Open your browser:
http://MONITORING_PUBLIC_IP:3000
