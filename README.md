# GitOps-Demo Customer1

Demo-Anwendung für den Kunden-Cluster Customer1 aus der Diplomarbeit [IT-S Managed Kubernetes](https://github.com/ITSGmbH/IT-S-Managed-Kubernetes---Diplomarbeit-TGE). Das Repository spielt das Repository eines Kunden: Argo CD im Kunden-Cluster holt die Manifeste von hier und rollt sie aus, ohne dass jemand auf den API-Server zugreift.

| Datei | Inhalt |
|-------|--------|
| `demo/demo-db.yaml` | Namespace `demo`, PostgreSQL mit drei Instanzen (CloudNativePG) |
| `demo/miniflux.yaml` | Miniflux (RSS-Reader), Service und HTTPRoute `demo.customer1.gehit.ch` |
| `argocd/application-demo.yaml` | Application für Argo CD, wird einmal im Kunden-Cluster angelegt |

Voraussetzungen im Kunden-Cluster: Basis-Paket mit Envoy Gateway und Argo CD, CloudNativePG als Application, Gateway `customer-gateway`.

Das Passwort für den Admin von Miniflux liegt nicht im Git. Es wird einmal von Hand angelegt:

```bash
kubectl create namespace demo
kubectl -n demo create secret generic miniflux-admin --from-literal=username=admin --from-literal=password='<password>'
kubectl apply -f argocd/application-demo.yaml
```

Miniflux startet beim ersten Mal mit einem Replikat (Datenbankmigration, Admin-Benutzer). Danach wird `replicas` per Commit auf 3 erhöht, Argo CD übernimmt die Änderung ohne Eingriff im Cluster.
