# TITAN PC LAB — Hardware-Update

## Start
1. Windows 10/11 und Python 3.10+ installieren; bei der Installation „Add Python to PATH“ aktivieren.
2. ZIP entpacken.
3. `START_TITAN_PC_LAB.bat` doppelklicken.

## Neu: Hardware-Erkennung
Der Tab **HARDWARE** liest über Windows CIM:
- Prozessor: Modell, Kerne, Threads und maximal gemeldeter Takt
- Mainboard: Hersteller, Modell und Version
- Arbeitsspeicher: Gesamtgröße, Anzahl der Module, gemeldete Geschwindigkeit und Hersteller
- Grafikkarten: Modell, Treiberversion und VRAM-Angabe, sofern Windows sie bereitstellt
- Laufwerke: Modell, Kapazität und gemeldeter Schnittstellen-/Medientyp
- Betriebssystem: Edition, Version, Build und Architektur

Die Hardwareliste kann über **Hardware erneut erkennen** aktualisiert werden. Nicht verfügbare Daten werden ausdrücklich so gekennzeichnet. Insbesondere können Windows-/Treiber-Schnittstellen bei einzelnen GPUs oder Geräten unvollständige Angaben liefern.

## Weitere Funktionen
- CPU-Auslastung
- RAM-Auslastung und Belegung
- Systemlaufwerk-Belegung und freier Speicher
- NVIDIA-Telemetrie über `nvidia-smi`, falls vorhanden (Temperatur, Auslastung, VRAM und Leistungsaufnahme)
- optionale Sensorabfrage aus LibreHardwareMonitor-WMI
- dunkles Dashboard und manuelle Aktualisierung

## Optionale Sensoren
LibreHardwareMonitor von der offiziellen Projektseite beziehen, starten und WMI-Unterstützung aktivieren (sofern in der verwendeten Version verfügbar). Danach TITAN PC LAB neu starten.
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor

## Noch nicht implementiert
- echte In-Game-FPS-/Frametime-Erfassung
- Lüfterkurven und Lüftersteuerung
- Übertaktung und Spannungs-/Power-Limit-Steuerung

Diese Funktionen brauchen zuverlässige, hardwareabhängige Schnittstellen. Diese Version schreibt absichtlich keine Lüfter- oder Taktwerte und verändert keine Spannungen. GPU-Auslastung ist kein FPS-Wert.

## EXE später erstellen
`BUILD_EXE.bat` kann später unter Windows verwendet werden. Die EXE wird danach in `dist\TITAN PC LAB.exe` erstellt.
