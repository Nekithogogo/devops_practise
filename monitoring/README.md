# Мониторинг (ПР14)

Prometheus, Grafana, Node Exporter и cAdvisor через Docker Compose на VM.

    mkdir -p ~/monitoring && cd ~/monitoring
    # скопировать compose.yml, prometheus.yml, datasources.yml
    sudo docker compose config -q
    sudo docker compose up -d

Все порты слушают только 127.0.0.1; доступ через SSH-проброс (-L 9090, -L 3000).
Пароль Grafana задаётся при первом входе и в Git не хранится.
dashboard.json импортируется через Dashboards -> New -> Import.

Примечание: для job cadvisor задан scrape_timeout 10s. На учебной VM (2 vCPU, 1.6 ГиБ)
опрос cAdvisor занимал 4–5 с и упирался в общий таймаут 5s, из-за чего пропадали точки.
