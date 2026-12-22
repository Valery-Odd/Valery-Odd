<img width="100%" src="./assets/header.svg" alt="Valery-Odd · DevOps Engineer">

## Привет, я Валерий 👋

Работал DevOps-инженером с коробочными решениями. Сейчас разбираюсь в мониторинге Linux и собираю учебные стенды. Пишу к ним инструкции, чтобы через пару месяцев самому не пришлось вспоминать, как всё запускать.

### Мой стек

<p>
<img alt="Linux" src="https://img.shields.io/badge/Linux-172337?style=for-the-badge&amp;logo=linux&amp;logoColor=FCC624">
<img alt="Docker" src="https://img.shields.io/badge/Docker-172337?style=for-the-badge&amp;logo=docker&amp;logoColor=42AEFF">
<img alt="Bash" src="https://img.shields.io/badge/Bash-172337?style=for-the-badge&amp;logo=gnubash&amp;logoColor=59E1BE">
<img alt="Git" src="https://img.shields.io/badge/Git-172337?style=for-the-badge&amp;logo=git&amp;logoColor=FF775D">
<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-172337?style=for-the-badge&amp;logo=prometheus&amp;logoColor=FF6647">
<img alt="Grafana" src="https://img.shields.io/badge/Grafana-172337?style=for-the-badge&amp;logo=grafana&amp;logoColor=FFAB40">
</p>

### [Графана для малюток ↗](https://github.com/Valery-Odd/grafana-for-babies)

Что случилось, если график CPU внезапно оборвался? Сервер упал или просто перестали приходить метрики?

Собрал стенд на Docker Compose, где это можно проверить. В гайде останавливаем Node Exporter на 45 секунд и сравниваем в Prometheus два запроса — `up{job="node"}` и `up{job="prometheus"}`. На дашборде Grafana видно, когда пропали данные и когда сбор возобновился.

[Открыть гайд](https://github.com/Valery-Odd/grafana-for-babies#readme) · [Посмотреть compose.yaml](https://github.com/Valery-Odd/grafana-for-babies/blob/main/compose.yaml)
