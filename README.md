# TITAN PC LAB

TITAN PC LAB ist ein Windows-Dashboard, das wichtige PC-Komponenten und Messwerte übersichtlich anzeigt. Diese Version wurde mit C# und WPF erstellt.

## Fertige App starten

1. Entpacke den gesamten Programmordner, falls du eine ZIP-Datei verwendest.
2. Öffne den Ordner `App`.
3. Starte `TITAN PC LAB.exe`.

Die App benötigt Windows und die **.NET 10 Desktop-Laufzeit**. Falls beim Start eine Meldung zu einer fehlenden Laufzeit erscheint, installiere die .NET 10 Desktop-Laufzeit für Windows und starte die App erneut: [Download für .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0).

Lass die Dateien neben der EXE im `App`-Ordner liegen. Die App startet möglicherweise nicht, wenn nur die EXE kopiert wird.

## Funktionen

- **Übersicht:** CPU- und Arbeitsspeicherauslastung, Systemlaufwerk, PC-Laufzeit und Verlauf der CPU- und GPU-Auslastung.
- **Hardware:** erkannte Angaben zu Prozessor, Mainboard, Arbeitsspeicher, Grafikkarte, Laufwerken und Windows.
- **Sensoren:** verfügbare Temperaturen, Lüfterdrehzahlen, Taktraten, Leistungswerte und weitere Messwerte; mit Suchfeld und Aktualisierung.
- **Lüfter & Sensoren:** zeigt erkannte Sensoren und kann FanControl öffnen.
- **OC-Einstieg:** Informationen zum Beobachten und Planen. Die App selbst ändert keine Übertaktungswerte.
- **Systembericht:** exportiert die erkannten Hardware- und Sensordaten als CSV-Datei.
- **Temperaturhinweise:** weist auf hohe CPU- oder GPU-Temperaturen hin, wenn die entsprechenden Werte verfügbar sind.

## Optionale Messwerte

- **NVIDIA-GPU:** Für GPU-Livewerte wie Auslastung, Temperatur, Speicher, Leistung und Lüfterdrehzahl wird `nvidia-smi` aus einem passenden NVIDIA-Treiber benötigt. Ohne passende NVIDIA-Hardware oder verfügbare Treiberdaten zeigt die App diese Werte als nicht verfügbar.
- **Weitere Sensoren und Lüfterdrehzahlen:** Installiere [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), starte es und aktiviere dort die WMI-Unterstützung, sofern sie in deiner Version verfügbar ist. Starte anschließend TITAN PC LAB neu.
- **Mainboard-Lüfter:** TITAN PC LAB übergibt die Regelung an [FanControl](https://github.com/Rem0o/FanControl.Releases/releases). Alternativ kannst du die Lüftereinstellungen im BIOS/UEFI verwenden. Ob FanControl einen Lüfter unterstützt, hängt vom jeweiligen PC ab.

Nicht verfügbare Sensoren werden als „Nicht verfügbar“ oder mit einem Strich angezeigt. Manche Messwerte hängen von Windows, Hardware und Treibern ab.

## Was die App nicht macht

TITAN PC LAB stellt in dieser Version Messwerte und Informationen bereit. Es ändert keine CPU- oder GPU-Taktraten, Spannungen, Power-Limits oder BIOS-Einstellungen. Die Lüfterregelung von Mainboard-Lüftern erfolgt über FanControl oder BIOS/UEFI, nicht direkt durch TITAN.

## Aus dem Quellcode erstellen

Zum Erstellen brauchst du das **.NET 10 SDK für Windows**. Öffne den Projektordner und starte `BUILD_CSHARP.bat`. Das Skript erstellt und startet die Anwendung. Die gebaute EXE liegt anschließend unter `bin\Release\net10.0-windows\`.

Die SDK-Downloadseite: [Download für .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0).
