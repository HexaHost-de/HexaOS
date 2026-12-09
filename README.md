# HexaOS

Quelloffenes Desktop-Image für Umsteiger von Windows: Spiele, Windows- und Android-Apps ohne Terminal, kein Lizenzserver. HexaOS ist eine dünne Schicht auf [Bazzite](https://bazzite.gg) (Universal Blue, Fedora Atomic mit KDE Plasma), gebaut mit [BlueBuild](https://blue-build.org) und auf den Rechnern per `bootc` aktualisiert.

> **Stand:** Grundgerüst. Die Images sind inhaltlich noch Bazzite, Branding, Apps und Installer folgen.

## Varianten

| Image | Basis | Für |
| --- | --- | --- |
| `ghcr.io/hexahost-de/hexaos` | `bazzite` | AMD- und Intel-Grafik |
| `ghcr.io/hexahost-de/hexaos-nvidia` | `bazzite-nvidia-open` | NVIDIA ab RTX 2000 |

GTX 900 und 1000 werden von `bazzite-nvidia-open` nicht unterstützt. Ob es dafür eine eigene Variante gibt, ist offen.

Tags: `testing` bekommt jeden Build von `main` und den nächtlichen Build. `stable` wird manuell über den Workflow `promote` befördert, frühestens sieben Tage nach dem Build.

## Repo-Struktur

```text
recipes/common.yml          Gemeinsame Module (Dateien, Signatur, später Pakete und Flatpaks)
recipes/hexaos.yml          Variante AMD/Intel
recipes/hexaos-nvidia.yml   Variante NVIDIA
files/system/               Wird 1:1 ins Wurzelverzeichnis des Images kopiert
.github/workflows/build.yml Bauen, signieren, pushen (täglich, bei Push und PR)
.github/workflows/promote.yml  testing → stable
cosign.pub                  Öffentlicher Schlüssel zur Signaturprüfung
```

## Einmalige Einrichtung (Maintainer)

1. Schlüsselpaar lokal erzeugen, **ohne** Passwort (die Action kann keins eingeben):
   ```bash
   COSIGN_PASSWORD="" cosign generate-key-pair
   ```
2. Inhalt von `cosign.key` als Repository-Secret `SIGNING_SECRET` eintragen (Settings → Secrets and variables → Actions).
3. `cosign.pub` committen. `cosign.key` niemals committen, die `.gitignore` schließt ihn aus.
4. Nach dem ersten erfolgreichen Build die Pakete `hexaos` und `hexaos-nvidia` unter ghcr.io auf **öffentlich** stellen, sonst brauchen die Clients ein Token.

## Installation auf einem bestehenden Bazzite- oder Fedora-Atomic-System

Erst auf das unsignierte Image wechseln, damit Schlüssel und Policy ins System kommen, danach auf das signierte:

```bash
sudo bootc switch ghcr.io/hexahost-de/hexaos:testing
systemctl reboot
sudo bootc switch --enforce-container-sigpolicy ghcr.io/hexahost-de/hexaos:testing
systemctl reboot
```

Zurück auf Bazzite geht jederzeit mit `sudo bootc switch ghcr.io/ublue-os/bazzite:stable`, die Daten bleiben erhalten.

## Signatur prüfen

```bash
cosign verify --key cosign.pub ghcr.io/hexahost-de/hexaos:testing
```

## Lizenz

Apache-2.0, siehe [LICENSE](LICENSE).
