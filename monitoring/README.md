# Мониторинг (ПР14)

Prometheus, Grafana, Node Exporter и cAdvisor через Docker Compose на VM.

    mkdir -p ~/monitoring && cd ~/monitoring
    # скопировать compose.yml, prometheus.yml, datasources.yml
    sudo docker compose config -q
    sudo docker compose up -d

Все порты слушают только 127.0.0.1; доступ через SSH-проброс (-L 9090, -L 3000).
Пароль Grafana задаётся при первом входе и в Git не хранится.
dashboard.json импортируется через Dashboards -> New -> Import.
