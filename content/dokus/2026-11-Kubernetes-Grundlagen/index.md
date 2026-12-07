+++
title = "Kubernetes Grundlagen"
date = 2026-11-30
description = "Die Grundlagen von Kubernetes: Pods, Deployments und Services lokal ausprobieren und verstehen, wie jjforge im Cluster läuft."

[extra]
tags = ["Kubernetes", "Container", "kubectl"]
+++

## Ausgangslage

In unserem anderen Lehrlingsprojekt entwickeln wir jjforge, eine
Code-Hosting-Plattform für Jujutsu. Die Entwicklungsumgebung läuft auf einem
Kubernetes-Cluster, auf den Argo CD neue Versionen automatisch ausrollt. Lokal
arbeite ich mit podman. Wie die Anwendung im Cluster betrieben wird, verstehe
ich noch nicht vollständig. Deshalb möchte ich die Grundlagen von Kubernetes
kennenlernen.

<!-- more -->

## Vorgehen

Zuerst habe ich mich mit der offiziellen Kubernetes-Dokumentation über die
Grundbausteine auseinandergesetzt. Danach habe ich mit kind einen lokalen
Cluster aufgesetzt und die Befehle der Reihe nach ausprobiert, statt sie nur
nachzulesen. Nach jedem Schritt habe ich mit `kubectl get pods` geprüft, wie
sich der Cluster verändert hat. Zum Schluss habe ich das Gelernte mit der Doku
und dem Code von jjforge verglichen, um zu verstehen, wie unsere Anwendung im
Cluster läuft.

### Was ist Kubernetes?

Kubernetes (kurz k8s) verwaltet Container auf einem oder mehreren Rechnern, dem
sogenannten Cluster. Man beschreibt in einer Datei, welcher Zustand gewünscht
ist, zum Beispiel: "drei Container mit nginx". Kubernetes sorgt dann selbst
dafür, dass dieser Zustand erreicht wird und erhalten bleibt. Sobald ein
Container abstürzt, startet Kubernetes automatisch einen neuen.

### Installation

Für die Übungen brauche ich einen lokalen Cluster. Dafür verwende ich kind
(Kubernetes in Docker), das einen ganzen Cluster in einem Container laufen
lässt. Dazu kommt noch `kubectl`, das Kommandozeilenwerkzeug für Kubernetes.
Beides installiere ich mit Homebrew:

```console
brew install kind kubectl
```

kind verwendet normalerweise Docker. Da ich für jjforge bereits podman verwende,
stelle ich kind auf podman um:

```console
echo 'export KIND_EXPERIMENTAL_PROVIDER=podman' >> ~/.zshrc
source ~/.zshrc
```

Danach erstelle ich den Cluster und prüfe, ob er läuft:

```console
kind create cluster
kubectl get nodes
```

`kubectl get nodes` zeigt die Rechner im Cluster an. Bei kind ist das nur einer:
`kind-control-plane`.

### Die Grundbausteine

| Baustein   | Aufgabe                                                     | Beispiel                                           |
| ---------- | ----------------------------------------------------------- | -------------------------------------------------- |
| Pod        | Kleinste Einheit, enthält einen oder mehrere Container      | Ein Container mit dem Webserver nginx              |
| Deployment | Sorgt dafür, dass immer eine bestimmte Anzahl Pods läuft    | "Es sollen immer drei nginx-Pods laufen"           |
| Service    | Macht die Pods unter einem festen Namen und Port erreichbar | Unter `nginx:80` antwortet einer der nginx-Pods    |
| Ingress    | Leitet Anfragen von aussen für eine Domain an einen Service | Anfragen an `beispiel.ch` gehen an Service `nginx` |

Die Pods erstellt man in der Praxis nicht direkt, sondern über ein Deployment.
Pods bleiben nicht lange bestehen und bekommen bei jedem Neustart eine neue
Adresse. Deshalb braucht es den Service, der immer gleich erreichbar bleibt.

### Ein Deployment erstellen

Als Beispiel verwende ich den Webserver nginx. In der Datei `nginx.yaml`
beschreibe ich ein Deployment mit zwei Pods und einen Service davor:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

Wichtig sind die Labels: Das Deployment erkennt seine Pods mit `app: nginx`, und
der Service leitet Anfragen an alle Pods mit genau diesem Label weiter.

Mit `apply` übergebe ich die Datei an den Cluster:

```console
kubectl apply -f nginx.yaml
kubectl get pods
```

### Skalieren

Um statt zwei Pods drei laufen zu lassen, reicht ein Befehl aus:

```console
kubectl scale deployment nginx --replicas=3
```

Sauberer ist es aber, `replicas` in der Datei selbst anzupassen und
`kubectl apply` wieder auszuführen. Dann stimmt auch die Datei mit dem Cluster
überein.

### Selbstheilung

Um zu sehen, wie Kubernetes reagiert, lösche ich einen Pod von Hand. Den Namen
nehme ich aus der Ausgabe von `kubectl get pods`:

```console
kubectl delete pod nginx-7b5cb969c4-2vnh9
kubectl get pods
```

Kubernetes startet sofort einen neuen Pod, weil das Deployment immer noch drei
erwartet. Mit `kubectl get pods -w` kann man dabei live zuschauen: Der Befehl
läuft weiter und zeigt jede Änderung an einem Pod als neue Zeile an.

### Auf nginx zugreifen

Der Service ist nur innerhalb des Clusters erreichbar. Mit `port-forward` leite
ich einen Port auf meinem Mac zum Service weiter:

```console
kubectl port-forward service/nginx 8081:80
```

Danach ist die nginx-Startseite unter `http://localhost:8081` erreichbar. Ich
verwende 8081, weil jjforge mit `mise run up` bereits Port 8080 belegt.

### Befehlsübersicht

| Befehl                                               | Wirkung                              |
| ---------------------------------------------------- | ------------------------------------ |
| `kubectl get pods`                                   | Pods anzeigen                        |
| `kubectl get deployments`                            | Deployments anzeigen                 |
| `kubectl get services`                               | Services anzeigen                    |
| `kubectl describe pod <name>`                        | Details und Ereignisse zu einem Pod  |
| `kubectl logs <name>`                                | Ausgabe eines Pods anzeigen          |
| `kubectl apply -f <datei>`                           | Datei an den Cluster übergeben       |
| `kubectl delete -f <datei>`                          | Alles aus der Datei wieder entfernen |
| `kubectl scale deployment <name> --replicas=<n>`     | Anzahl Pods ändern                   |
| `kubectl port-forward service/<name> <lokal>:<ziel>` | Port weiterleiten                    |

Zum Schluss räume ich auf:

```console
kubectl delete -f nginx.yaml
kind delete cluster
```

### Übertragen auf jjforge

Seit Version 0.9.0 besteht jjforge aus drei Diensten, die im Cluster laufen:

- **server:** in Spring Boot geschrieben, zuständig für Anmeldung, Tokens,
  Organisationen und Issues. Er speichert seine Daten in Postgres.
- **vcs:** in Rust geschrieben, das jj-Backend. Es speichert Repositories und
  Reviews in einem Object Store.
- **web:** ein nginx in einem eigenen Image, das die React-App ausliefert.

Jeder läuft als eigenes Deployment mit einem Service davor. Ein Ingress verteilt
die Anfragen nach dem Pfad: `/api`, `/oauth` und `/.well-known` gehen an den
server, alles andere an web.

Neue Versionen spielt Argo CD automatisch ein. Es erzeugt die Kubernetes-Dateien
aus einem Helm-Chart und wendet sie im Cluster an, ähnlich wie ich es lokal mit
`kubectl apply` gemacht habe. Helm und Argo CD möchte ich in einer späteren Doku
genauer anschauen.

## Reflexion

Kubernetes wirkte am Anfang sehr umfangreich, weil es viele neue Begriffe gibt.
Mit den vier Grundbausteinen Pod, Deployment, Service und Ingress hatte ich aber
schnell einen Überblick. Was mir geholfen hat, war, die Befehle mit kind lokal
auszuprobieren, statt nur darüber zu lesen.

Was ich auch sehr interessant fand, war, dass bei der Selbstheilung direkt ein
neuer Pod hinzukommt, nachdem man einen gelöscht hat.

Mit diesem Wissen kann ich jetzt besser nachvollziehen, wie jjforge im Cluster
läuft und warum jeder Dienst einen eigenen Service hat.
