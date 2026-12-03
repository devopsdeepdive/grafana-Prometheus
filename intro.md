Prometheus collects and stores time-series metrics, while Grafana connects to Prometheus as a data source to visualize those metrics in interactive dashboards and alerts. Together, they form a standard monitoring setup for servers, applications, and Kubernetes clusters


How They Work Together

• Prometheus (Metrics & Alerting): Scrapes metrics over HTTP from targets or exporters (such as Node Exporter on port 9100), stores time-series data, and evaluates queries using PromQL (default port 9090).
• Grafana (Visualization & Observability): Queries Prometheus (and other sources like Loki or Tempo) to build charts, tables, and alerts on customizable dashboards (default port 3000).
