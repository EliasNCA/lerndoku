+++
title = "Podman Grundlagen"
date = 2026-12-16
description = "Die Grundlagen von Podman: Images bauen, Container verwalten und verstehen, wie jjforge lokal in Containern läuft."

[extra]
tags = ["Podman", "Container", "Images"]
+++

## Ausgangslage

In unserem jjforge Lehrlingsprojekt laufen der Server, vcs und die Web-App lokal
in Containern, die ich mit `mise run up` starte. Dafür verwenden wir Podman. Für
die Web-App habe ich bereits ein eigenes Dockerfile geschrieben, als wir sie aus
dem Server herausgelöst haben. Was dabei im Hintergrund genau passiert, möchte
ich besser verstehen. Deshalb lerne ich die Grundlagen von Podman kennen und
schaue mir mein Dockerfile noch einmal genauer an.

<!-- more -->

## Vorgehen

Zuerst habe ich nachgelesen, was Images und Container sind und wie sich Podman
von Docker unterscheidet. Danach habe ich die wichtigsten Befehle an einem
einfachen Container ausprobiert. Zum Schluss habe ich mein Dockerfile für die
Web-App von jjforge Schritt für Schritt durchgearbeitet und damit
experimentiert.

### Was ist Podman?

Podman ist ein Werkzeug, um Container zu bauen und laufen zu lassen. Ein
**Image** ist eine Vorlage, die ein Programm mit allem enthält, was es zum
Laufen braucht. Ein **Container** ist eine laufende Instanz eines Images. Aus
einem Image kann man beliebig viele Container starten.

Die Befehle von Podman sind fast gleich wie bei Docker. Aber es gibt zwei
wichtige Unterschiede:

- **Kein Daemon:** Docker braucht einen Hintergrunddienst, über den alle
  Container laufen. Podman startet die Container direkt.
- **Rootless:** Podman kann Container ohne Root-Rechte laufen lassen. Das ist
  sicherer, weil ein Container dann nicht automatisch Root-Rechte auf dem
  Rechner hat.

### Installation

Container brauchen einen Linux-Kernel. Auf dem Mac läuft Podman deshalb in einer
kleinen Linux-VM, der sogenannten Podman-Machine. Ich installiere Podman mit
Homebrew und lege die Machine an:

```console
brew install podman
podman machine init
podman machine start
```

Mit `podman info` prüfe ich, ob Podman die Machine erreicht.

### Die wichtigsten Befehle

| Befehl                          | Beschreibung                                  |
| ------------------------------- | --------------------------------------------- |
| `podman pull <image>`           | Lädt ein Image herunter                       |
| `podman images`                 | Zeigt alle lokalen Images                     |
| `podman run <image>`            | Startet einen neuen Container aus einem Image |
| `podman ps`                     | Zeigt die laufenden Container                 |
| `podman ps -a`                  | Zeigt auch die gestoppten Container           |
| `podman logs <container>`       | Zeigt die Ausgabe eines Containers            |
| `podman exec <container> <cmd>` | Führt einen Befehl im laufenden Container aus |
| `podman stop <container>`       | Stoppt einen Container                        |
| `podman rm <container>`         | Löscht einen gestoppten Container             |
| `podman rmi <image>`            | Löscht ein Image                              |
| `podman build`                  | Baut ein Image aus einem Dockerfile           |

### Ein erster Container

Zum Ausprobieren starte ich nginx im Hintergrund (`-d`) und leite Port 8081 auf
meinem Mac an Port 80 im Container weiter (`-p`):

```console
podman run -d --name test -p 8081:80 docker.io/library/nginx:alpine
podman ps
```

Unter <http://localhost:8081> erscheint jetzt die Startseite von nginx. Mit den
anderen Befehlen aus der Tabelle schaue ich in den Container hinein und räume
danach wieder auf:

```console
podman logs test
podman exec test cat /etc/nginx/conf.d/default.conf
podman stop test
podman rm test
```

Beim Image gebe ich den vollen Namen mit der Registry `docker.io` an. Bei einem
kurzen Namen wie `nginx:alpine` muss Podman sonst selbst herausfinden, aus
welcher Registry das Image kommt, und fragt unter Umständen nach. Die übrigen
Befehle sprechen den Container über seinen Namen `test` an, den ich mit `--name`
vergeben habe.

### Mein Dockerfile für die Web-App

Früher hat der Server die Web-App in sein Jar gepackt und selbst ausgeliefert.
Damit die Web-App unabhängig vom Server laufen kann, habe ich für sie ein
eigenes Image gebaut. Das Dockerfile liegt in `platform/web/app/Dockerfile`:

```dockerfile
# Built from the repository root: the web app generates its API client from
# the contract in contracts/openapi, and the app itself is in platform/web,
# so the context has to include both.

FROM node:26.13.1-slim@sha256:e6bedef217677b276c591795e169840edd9096dbf13f29df8ef8d1856b8820bc AS build
# Node 25 stopped bundling Corepack, so it comes from npm.
RUN npm install --global corepack@0.36.0 && corepack enable
# The web install generates the API client from the bundled contract, so the
# contract is bundled first. Corepack reads the pinned pnpm version from the
# working directory, so each package is built from its own.
WORKDIR /src/contracts/openapi
COPY contracts/openapi ./
RUN pnpm install --frozen-lockfile && pnpm exec redocly bundle openapi.yaml --output ../openapi.yaml
WORKDIR /src/platform/web
COPY platform/web ./
RUN pnpm install --frozen-lockfile && pnpm build

FROM nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03
COPY platform/web/app/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/platform/web/app/dist /app/
```

Das Dockerfile hat zwei Stufen (Multi-Stage-Build):

1. **`build`:** In einem Node-Image wird zuerst der OpenAPI-Vertrag zu einer
   Datei gebündelt, denn die Web-App erzeugt ihren API-Client daraus. Danach
   baut `pnpm build` die Web-App in den Ordner `dist`.
2. **Das fertige Image:** Es basiert auf nginx und übernimmt mit
   `COPY --from=build` nur den Ordner `dist` aus der ersten Stufe. Node, pnpm
   und `node_modules` landen nicht im fertigen Image.

Weitere Punkte, die ich dabei gelernt habe:

| Was                                   | Warum                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| Build-Kontext ist das Repository-Root | Der Build braucht `contracts/openapi` und `platform/web`                       |
| `.dockerignore`                       | `node_modules` und `dist` werden im Image neu gebaut und nicht vom Mac kopiert |
| `nginx-unprivileged`                  | nginx läuft nicht als root und hört deshalb auf Port 8080 statt 80             |
| `@sha256:...` hinter der Version      | Das Base-Image ist genau festgelegt und ändert sich nicht unbemerkt            |

Im Server-Dockerfile ist dafür die Stufe weggefallen, die vorher die Web-App
gebaut hat. Es bündelt jetzt nur noch den Vertrag.

### Image bauen und vergleichen

Ich baue das Image mit demselben Befehl, den auch `mise run up` verwendet. Der
Punkt am Schluss ist der Build-Kontext, also das Repository-Root:

```console
podman build --tag ghcr.io/nca-apprentices/jjforge-web:latest --file platform/web/app/Dockerfile .
podman images
```

```console
REPOSITORY                             TAG     IMAGE ID      CREATED      SIZE
ghcr.io/nca-apprentices/jjforge-web    latest  f17996772dc9  13 days ago  61.8 MB
docker.io/nginxinc/nginx-unprivileged  <none>  cdccc05ccd31  8 weeks ago  61.4 MB
docker.io/library/node                 <none>  e1f9d82ec088  4 weeks ago  277 MB
ghcr.io/nca-apprentices/jjforge-vcs    latest  ebfce48a540d  3 weeks ago  57.4 MB
docker.io/library/rust                 <none>  ab624ff5404f  5 weeks ago  836 MB
```

Das fertige Web-Image ist 61.8 MB gross und damit nur etwa 0.4 MB grösser als
das nginx-Image, auf dem es aufbaut. Das Node-Image, mit dem die erste Stufe
startet, hat allein schon 277 MB. Node, pnpm und die `node_modules` landen dank
dem Multi-Stage-Build nicht im fertigen Image. Bei vcs ist der Unterschied noch
grösser: Das Rust-Image hat 836 MB, das fertige vcs-Image nur 57.4 MB.

### Experiment: Volumes und Netzwerk

Ich habe das Web-Image einmal allein gestartet:

```console
podman run --rm -p 8080:8080 ghcr.io/nca-apprentices/jjforge-web:latest
```

Die Seite lädt, aber Anfragen an die API kommen nicht beim Server an. Allein
weiss nginx im Container nicht, dass es den Server gibt.

Das sehe ich, wenn ich die API direkt abfrage:

```console
curl -i http://localhost:8080/api/v1/me
```

Statt JSON vom Server kommt mit `Content-Type: text/html` die Startseite der
Web-App zurück.

Mit `mise run up` funktioniert es aus zwei Gründen:

- **Volume:** Compose hängt die Datei `deploy/web.conf` von aussen in den
  Container ein. Darin steht, dass nginx `/api` an den Server weiterleiten soll.
  Das Image selbst bleibt dabei unverändert.
- **Netzwerk:** Compose legt alle Dienste in ein gemeinsames Netzwerk, in dem
  sie sich über den Namen erreichen. Deshalb findet nginx den Server unter
  `http://server:8080`.

Dass die Datei wirklich im Container liegt, sehe ich mit:

```console
mise run compose exec web cat /etc/nginx/routes/server.conf
```

### Zusammenspiel in jjforge

`mise run up` macht zwei Dinge: Zuerst baut es mit `podman build` die Images für
server, vcs und web. Danach startet es mit docker-compose alle Dienste aus
`deploy/compose.yaml`. docker-compose spricht dabei nicht mit Docker, sondern
mit dem Docker-kompatiblen Socket der Podman-Machine. Deshalb zeigt `podman ps`
auch die Container, die Compose gestartet hat. Umgekehrt zeigt
`mise run compose ps` nur die Container von jjforge. Einen Container, den ich
selbst mit `podman run` starte, kennt Compose nicht. Vergleichen kann ich das
mit:

```console
mise run compose ps
podman ps
```

Im Kubernetes-Cluster übernimmt der Ingress die Aufgabe von `web.conf`: Er
schickt `/api`, `/oauth` und `/.well-known` an den Server und alles andere an
die Web-App. Wie das im Cluster funktioniert, habe ich in meiner Lerndoku
[Kubernetes Grundlagen](@/dokus/2026-11-Kubernetes-Grundlagen/index.md)
beschrieben.

## Reflexion

Mein Dockerfile für die Web-App verstehe ich jetzt deutlich besser. Vorher
wusste ich zum Beispiel nicht, warum wir `nginx-unprivileged` verwenden und
warum Node trotz 277 MB nicht im fertigen Image landet.

Gestolpert bin ich beim Vergleich von `podman ps` und `mise run compose ps`.
Compose zeigte zuerst nichts an, weil der jjforge-Stack nicht lief. Daran habe
ich gemerkt, dass Compose nur seine eigenen Container kennt.
