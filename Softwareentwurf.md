Umgesetzt werden soll eine C#-(Konsolen)anwendung zur Kategorisierung von Bildern, die vom User übergeben werden.
Das Modelltraining erfolgt im Entwicklungsprozess und wird mit ausgeliefert, kann aber auch vom User erneut durchgeführt werden.

Für das Training wird die AutoML-Funktionalität in der ML.NET-Erweiterung genutzt. Diese wählt automatisch den besten Algorithmus für das Training aus. 

Insgesamt lässt sich das Programm in mehrere Bestandteile gliedern:
* Bezug des Datasets aus einer Datenbank mit notwendigen Metadaten
* Modelbuilder und Modelconsumption für Bilder
* Eingabe von lokal gespeicherten Bildern (eines oder ein Ordner mit Bildern), Ausgabe der Kategorisierung in der Konsole oder csv-Datei, ggf. Sortierung der Bilder in Unterordner


![Activity_and_Usecase-1](https://www.plantuml.com/plantuml/png/RP5BJiCm48RtFiKegnQf706LHwKY6jXa1Uh2gIVE26SI-O4gpiCnkil5i9rGGE255_Fu_szcrivBwqDdX5XSB66rkeBYjkU6j98U2GOxdXhaGa1yERkLmNV8uwaGzmqKDsGKMdYDrRgtv0WjClGfLiRV6F1M4kTm0Rv55adcPUhRGt6NV8P6AdWFy6GLnquarbWdsspvy4Cyi8QEF9IxoyTDDHTS1wTbZK0CswhShRBcd8kymnSm6eSm-LTdglst0O8BXuW8WHNKwFpuuKcVEIPcOeL7KC4UsgdwLnRQnEZH6gcYqAAJH-gaGNYMhO6ttchCeotdhZzBojvkG8hIblyPOiEAcXIE1nD2h95LlDyd "Activity_and_Usecase-1")


