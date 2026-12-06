# 💳 Billing Service (`billing-service`)

Eigenständiger gRPC-Microservice zur automatischen Berechnung von Routengebühren und Erstellung von Rechnungen für den angebundenen [Boat Route Service (`ship-service`)](https://github.com/<EUER_GITHUB_USER>/ship-service) (Team Ship).

---

## 🏗️ Architektur & Integration

### Architektur-Überblick

<img width="2449" height="1632" alt="image" src="https://github.com/user-attachments/assets/9cd47520-3c16-4c65-bdfd-04391faef4b2" />

Der `billing-service` agiert innerhalb des Kubernetes-Clusters (Namespace `ship`) als **interner gRPC-Server** und bildet die Abrechnungsdomäne des Gesamtsystems ab:

1. **Interne gRPC-Schnittstelle (`billing-service:9001`):** Beim Anlegen einer neuen Schiffsroute im `ship-service` (`POST /api/v1/boat-routes`) wird synchron die gRPC-Methode `BillingService.CreateInvoice` aufgerufen.
2. **Gebührenberechnung & Rechnungsstellung:** Der Service wertet den Routen-Owner (`FreeOwner` / VIP-Status) sowie Start- und Zielort (`StateCapital` / Landeshauptstädte) aus, berechnet den Gesamtbetrag, generiert eine eindeutige Rechnungs-ID (`Bill-ID`) und gibt eine strukturierte `InvoiceResponse` zurück.
3. **Klare Domänentrennung:** Durch die Auslagerung der Abrechnungslogik in einen eigenen Microservice bleibt der `ship-service` schlank und unabhängig von Änderungen an Preismodellen oder VIP-Regeln.

---

## 🛠️ Verwendete Technologien

* **Sprache & Runtime:** Java 21 (Eclipse Temurin)
* **Framework:** Spring Boot (gRPC Server Integration)
* **Kommunikation & Schnittstellen:** **gRPC & Protocol Buffers** (`.proto` Contract-First)
* **Code-Generierung:** Protobuf Maven Plugin, Lombok
* **Containerisierung & Orchestrierung:** Docker, Kubernetes (HTW-Cluster, Namespace `ship`)
* **CI/CD:** GitHub Actions (Build, Tests, Docker Image Build & Push, Kubernetes Rollout)

---

## 📡 gRPC-Schnittstelle (`billing_service.proto`)

Die Kommunikation erfolgt binär über **HTTP/2 + Protocol Buffers** auf Port **`9001`**.

* **Service:** `BillingService`
* **RPC-Methode:** `CreateInvoice(InvoiceRequest) returns (InvoiceResponse)`

| Nachricht | Felder | Beschreibung |
| :--- | :--- | :--- |
| **`InvoiceRequest`** | `route_id`, `owner`, `start_location`, `end_location` | Eingangsdaten der neu erstellten Schiffsroute |
| **`InvoiceResponse`** | `bill_id`, `owner`, `fee`, `status` | Generierte Rechnung inkl. berechneter Gebühr und Zahlungsstatus |

---

## 💰 Gebühren- & Geschäftslogik (Anpassbar - Hier ein Beispiel)

Die Erstellung einer Schiffsroute ist kostenpflichtig. Für das Anfahren oder Abfahren deutscher Landeshauptstädte fällt eine zusätzliche Gebühr an. VIP-Owner (`FreeOwner`) sind vollständig von allen Gebühren befreit:

| Fall / Bedingung | Berechnung | Gesamtgebühr | Rechnungsstatus |
| :--- | :--- | :--- | :--- |
| **VIP-Owner (`FreeOwner`)** | Vollständig befreit | **`0,00 €`** | `PAID` |
| **Start & Ziel sind Landeshauptstädte (`StateCapital`)** | `7,50 €` Grundgebühr + `30,00 €` | **`37,50 €`** | `ISSUED` |
| **Start oder Ziel ist eine Landeshauptstadt** | `7,50 €` Grundgebühr + `15,00 €` | **`22,50 €`** | `ISSUED` |
| **Keine Landeshauptstadt beteiligt** | `7,50 €` Grundgebühr + `0,00 €` | **`7,50 €`** | `ISSUED` |

* **Grundgebühr:** `7,50 €` pro erstellter Route (für Nicht-VIP-Owner)

---

## 🚀 Deployment & Betrieb im Cluster

* **Kubernetes-Namespace:** `ship`
* **Interner Service-Endpunkt:** `billing-service:9001` (nur cluster-intern erreichbar, kein direkter öffentlicher Ingress notwendig)
* **Resilienz im Gesamtsystem:** Sollte der `billing-service` während eines Rollouts oder Neustarts kurzzeitig nicht erreichbar sein, fängt der `ship-service` die `StatusRuntimeException` ab und speichert die Route dennoch erfolgreich mit dem Fallback-Status `BILLING_UNAVAILABLE`.

---

## 🧪 Lokale Ausführung & Tests

* **Projekt bauen & Tests ausführen:**
  ```bash
  ./mvnw test
