Der ELk-Stack besteht aus den Produkten:
- Elasticsearch
- Logstash
- Kibana

## Elasticsearch
wird zum Speichern und Abfragen der gesammelten Daten verwendet, also unsere Datenbank in der wir die einzelnen Logeinträge speichern und die uns eine performante Suche und Filterung dieser ermöglicht.
Elasticsearch ist eine NOSQ_-Datenbank basierend auf der Lucene-Suchengine.

## Logstash
verwenden wir für das Sammeln von Daten (in unserem Fall Logeinträge) und dem transformieren dieser verwendet.
So kann Logstash z.B. dazu verwendet werden, die Daten aus unterschiedlichen Quellen und Formaten in ein einheitliches Format zu transformieren.
Zudem können hier auch verschiedene Filter definiert werden, die dann bei der Transformation und Indizierung zur Anwendung kommen und dann schlussendlich nach Elasticsearch gesendet werden.

## Kibana
bietet eine Benutzeroberfläche für die Analyse und Visualisierung der Daten.
So können die Daten z.B.durch die Anwendung verschiedener Metriken aufbereitet werden und in verschjieden Arten dargestellt werden, z.B. in verschiedenen Charts.
