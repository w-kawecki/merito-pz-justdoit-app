# JustDoIt — Cloud-Native Task Manager (Microsoft Azure)

[![CD - Automated Cloud Deployment](https://github.com/w-kawecki/merito-pz-justdoit-app/actions/workflows/deploy.yml/badge.svg)](https://github.com/w-kawecki/merito-pz-justdoit-app/actions/workflows/deploy.yml)
![Release](https://img.shields.io/badge/release-v1.0.0--rc1-blue)
![Cloud](https://img.shields.io/badge/cloud-Microsoft%20Azure%20(italynorth)-0078D4)
![Node.js](https://img.shields.io/badge/Node.js-22%20LTS-339933)
![IaC](https://img.shields.io/badge/IaC-Terraform-7B42BC)

**Live URL (Aplikacja Web HTTPS):** https://app-justdoit-web-96157.azurewebsites.net  
**API Healthcheck (HTTPS):** https://app-justdoit-api-96157.azurewebsites.net/health

---

## 1. Opis projektu, autorzy i role

**JustDoIt** to wielowarstwowa aplikacja webowa (3-tier) typu *Task Manager* zaprojektowana i wdrożona jako aplikacja cloud-native w chmurze **Microsoft Azure** w ramach przedmiotu *Projekt zespołowy: Aplikacja w wybranej chmurze publicznej* (Uniwersytet WSB Merito we Wrocławiu).

**Cel biznesowy:** Dostarczenie niezawodnego, bezpiecznego narzędzia do zarządzania zadaniami z pełną izolacją sieciową warstwy danych, automatycznymi testami jakościowymi (API + E2E) oraz kontrolą kosztów chmury (FinOps).

### Zespół projektowy i podział ról
| Imię i nazwisko | Nr albumu | Rola w projekcie | Zakres odpowiedzialności |
| :--- | :--- | :--- | :--- |
| **Władysław Kawecki** | `96157` | **Project Manager (PM) / Cloud & DevOps Engineer / Full-Stack Developer** | Zarządzanie tablicą GitHub Projects (Kanban), architektura 3-tier i IaC (Terraform), hardening sieciowy (NSG/TLS/OIDC), implementacja Frontend & Backend, konfiguracja CI/CD, testy Supertest/Playwright, monitoring i FinOps |

---

## 2. Stos technologiczny

| Warstwa | Technologia | Rola w architekturze |
| :--- | :--- | :--- |
| **Frontend (Web)** | React + Vite + Node.js (`server.mjs`) + `edge-guard.js` | Interfejs użytkownika SPA, walidacja po stronie klienta, obsługa trybu offline i awarii `5xx` |
| **Backend (App)** | Node.js 22 LTS + Express.js | REST API (`/api/tasks`, `/health`), walidacja danych, nagłówki bezpieczeństwa, logowanie JSON |
| **Baza danych (DB)** | Azure Database for PostgreSQL Flexible Server 16 (`GP_Standard_D2ads_v5`) | Trwałe przechowywanie zadań w izolowanej podsieci prywatnej bez dostępu publicznego |
| **Infrastruktura (IaC)** | Terraform (`azurerm ~> 4.0`) | Pełna definicja VNet, 3 podsieci, NSG, Private DNS, App Service Plan (`B1`) i usług monitoringu |
| **CI/CD i Bezpieczeństwo** | GitHub Actions, OIDC, TruffleHog, Trivy | Automatyczne skanowanie sekretów i podatności, bezhasłowe wdrażanie do Azure |
| **Testy jakościowe** | Vitest + Supertest, Playwright (Chromium Headless) | Testy integracyjne REST API, testy regresji edge cases oraz automatyczne testy E2E UI |
| **Observability & FinOps** | Azure Log Analytics, Application Insights, Cost Management Budgets | Centralne logi KQL, dashboard metryk HTTP/Latency/CPU/RAM, alert budżetowy `$10.00` |

---

## 3. Architektura systemu (Mermaid.js)

System wykorzystuje izolowaną sieć wirtualną **`vnet-justdoit`** w regionie **`italynorth`** podzieloną na 3 dedykowane podsieci z przypisanymi grupami bezpieczeństwa sieciowego (**NSG**) oraz wymuszonym szyfrowaniem **HTTPS / TLS 1.2**.

```mermaid
graph TD
    Client["Użytkownik / Przeglądarka"] -->|"HTTPS / 443 (TLS 1.2)"| Web["App Service Web (Frontend SPA)<br/>app-justdoit-web-96157"]
    Client -->|"HTTPS / 443 (CORS + JSON)"| App["App Service API (Node.js 22 LTS)<br/>app-justdoit-api-96157"]
    GitHub["GitHub Actions CI/CD<br/>(OIDC + Supertest + Playwright)"] -->|"ZipDeploy (HTTPS)"| Web
    GitHub -->|"ZipDeploy + Healthcheck"| App

    subgraph AzureVNet["Azure VNet: vnet-justdoit (italynorth)"]
        subgraph PublicSubnet["Podsieć Publiczna: snet-public-web"]
            Web
        end

        subgraph PrivateAppSubnet["Podsieć Prywatna: snet-private-app (VNet Integration)"]
            App
        end

        subgraph PrivateDBSubnet["Podsieć Prywatna: snet-private-db (No Public Access)"]
            DB[("PostgreSQL 16 Flexible Server<br/>psql-justdoit-prod2 :5432")]
            PDNS["Private DNS Zone<br/>justdoit.postgres.database.azure.com"]
        end
    end

    subgraph Observability["Monitoring & FinOps"]
        Logs["Log Analytics Workspace<br/>law-justdoit-prod"]
        AppInsights["Application Insights<br/>appi-justdoit-prod"]
        Budget["Azure Cost Management<br/>Budget $10.00 (50% / 80% / 100%)"]
    end

    subgraph Security["Reguły Sieciowe (NSG)"]
        NSG1["nsg-web: Allow 80/443, Deny 22/3389"]
        NSG2["nsg-app: Allow 8080 z Web, Deny All"]
        NSG3["nsg-db: Allow 5432 wyłącznie z App"]
    end

    App -->|"TCP / 5432 (SSL + Private DNS)"| DB
    DB -.->|"DNS Resolution"| PDNS
    App -->|"Console & HTTP Logs"| Logs
    DB -->|"PostgreSQLLogs"| Logs
    App -->|"Telemetria & Latency"| AppInsights

    Web --- NSG1
    App --- NSG2
    DB --- NSG3
```

---

## 4. Specyfikacja REST API

Wszystkie produkcyjne wywołania API odbywają się wyłącznie po **HTTPS (TLS 1.2+)** w formacie `application/json`. Dostęp z przeglądarki jest ograniczony polityką **CORS** (`CORS_ORIGIN`) wyłącznie do domeny warstwy Web (`https://app-justdoit-web-96157.azurewebsites.net`).

### Autoryzacja i wymagania protokołu HTTP
* **Autoryzacja:** W wersji `v1.0.0-rc1` endpointy aplikacji są otwarte dla warstwy Web (uwierzytelnianie użytkowników OAuth zaplanowano w backlogu `v2.0`); dostęp administracyjny i wdrożeniowy do chmury chroniony jest przez **Azure Managed Identity + GitHub OIDC** (brak statycznych kluczy).
* **Wymagane nagłówki dla `POST` / `PUT` / `PATCH`:** `Content-Type: application/json`.
* **Walidacja danych:** Pole `title` jest wymagane, niepuste, maksymalnie `120` znaków, bez znaczników HTML (`<script>` itp.); limit payloadu wynosi `50kb`.

### Tabela punktów końcowych
| Metoda | Endpoint | Wymagane parametry / Body | Autoryzacja / Dostęp | Opis | Kody statusu HTTP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | Brak | Publiczny (Azure Health Probe) | Weryfikacja żywotności API i połączenia z bazą PostgreSQL (`SELECT 1`) | `200 OK`, `500 Internal Server Error` |
| `GET` | `/api/health` | Brak | Publiczny (alias `/health`) | Alias diagnostyczny dla starszych integracji i skryptów | `200 OK`, `500 Internal Server Error` |
| `GET` | `/api/tasks` | Brak | CORS (`CORS_ORIGIN`) | Pobranie pełnej listy zadań z bazy PostgreSQL | `200 OK`, `503 Service Unavailable` |
| `POST` | `/api/tasks` | JSON: `title` (wymagane, 1–120 znaków), opcjonalnie: `category`, `priority`, `status`, `due_date` | CORS (`CORS_ORIGIN`) | Utworzenie nowego zadania po walidacji payloadu | `201 Created`, `400 Bad Request`, `503 Service Unavailable` |
| `PUT` / `PATCH` | `/api/tasks/:id` | Parametr ścieżki `:id` (int) + JSON z aktualizowanymi polami | CORS (`CORS_ORIGIN`) | Aktualizacja istniejącego zadania (np. zmiana statusu wykonania) | `200 OK`, `400 Bad Request`, `404 Not Found` |
| `DELETE` | `/api/tasks/:id` | Parametr ścieżki `:id` (int) | CORS (`CORS_ORIGIN`) | Trwałe usunięcie wybranego zadania z bazy danych | `200 OK` / `204 No Content`, `404 Not Found` |
| `*` | `/api/*` | — | — | Obsługa nieistniejących ścieżek API | `404 Not Found` |

---

## 5. Quick Start (Uruchomienie lokalne w < 5 minut)

### Wymagania wstępne
* **Node.js 22 LTS** oraz **npm**
* Działająca lokalna instancja **PostgreSQL 16** (lub kontener Docker)

### Kroki uruchomienia

```bash
# 1. Klonowanie repozytorium
git clone https://github.com/w-kawecki/merito-pz-justdoit-app.git
cd merito-pz-justdoit-app

# 2. Konfiguracja zmiennych srodowiskowych na podstawie szablonu
cp .env.example .env
# Uzupelnij DATABASE_URL / DB_PASS w pliku .env (oraz backend/.env jesli uruchamiasz z podkatalogu)

# 3. Uruchomienie lokalnej bazy PostgreSQL (jesli nie masz zainstalowanej lokalnie)
docker run -d --name justdoit-pg \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=your_secure_password_here \
  -e POSTGRES_DB=justdoit \
  -p 5432:5432 postgres:16

# 4. Instalacja zaleznosci i uruchomienie Backendu (port 8080)
cd backend
npm install
cp ../.env .env
npm run dev
```

W drugim oknie terminala uruchom warstwę **Frontend (port 5173)**:

```bash
cd frontend
npm install
npm run dev
```

Aplikacja będzie dostępna lokalnie pod adresem `http://localhost:5173`, a API pod `http://localhost:8080/health`.

---

## 6. Bezpieczeństwo, Hardening, FinOps i Monitoring

### Bezpieczeństwo (Hardening)
* **Izolacja sieciowa:** Baza danych `psql-justdoit-prod2` posiada wyłączony dostęp publiczny (`public_network_access_enabled = false`) i akceptuje ruch wyłącznie z podsieci `snet-private-app` na porcie `5432`. Porty administracyjne `22` (SSH) oraz `3389` (RDP) są zablokowane w regułach NSG.
* **Transport i nagłówki:** Wymuszone `https_only = true`, `minimum_tls_version = "1.2"`, wyłączone FTPS oraz nagłówki `Strict-Transport-Security`, `X-Content-Type-Options: nosniff` i `X-Frame-Options: DENY`.
* **Brak sekretów w kodzie:** Wdrożenia GitHub Actions korzystają z federacji tożsamości **OIDC**, a każdy commit skanowany jest przez **TruffleHog** oraz **Trivy**.

### Optymalizacja kosztowa (FinOps)
W usłudze **Azure Cost Management -> Budgets** skonfigurowano miesięczny budżet **`budget-justdoit-finops`** z limitem **$10.00 USD** (`Resets monthly`) oraz powiadomieniami e-mail:

| Typ warunku | Próg alarmowy | Kwota | Procedura reakcji |
| :--- | :--- | :--- | :--- |
| `Actual cost` | **50%** | `$5` | Przegląd zużycia zasobów w Cost Analysis |
| `Actual cost` | **80%** | `$8` | Audyt aktywnych zasobów (`B1` / `B1ms`) i wygaszenie środowisk testowych |
| `Actual cost` | **100%** | `$10` | Natychmiastowe zatrzymanie lub usunięcie zasobów (`terraform destroy`) |

### Monitoring (Observability)
* **Health Check:** Endpoint `GET /health` podpięty pod sondę **Azure App Service Health Check** (`health_check_path = "/health"`).
* **Centralne logi:** `law-justdoit-prod` (Log Analytics, retencja 30 dni) zbiera `AppServiceConsoleLogs`, `AppServiceHTTPLogs`, `AppServiceAppLogs` oraz `PostgreSQLLogs`.
* **Dashboard:** `appi-justdoit-prod` oraz dashboard Azure Portal wizualizują w czasie rzeczywistym liczbę żądań HTTP (`2xx/4xx/5xx`), średni czas odpowiedzi API (ms), zużycie CPU (%) i RAM (%).

---

## 7. Testy automatyczne (API + E2E) i CI/CD

Jakość kodu weryfikowana jest lokalnie oraz w potoku `.github/workflows/deploy.yml` po każdym wdrożeniu na gałąź `main` (job **`e2e-tests`** w trybie **Headless**):

```bash
cd tests
npm install
npx playwright install chromium

# Testy integracyjne REST API i edge cases (Supertest + Vitest)
LIVE_API_URL="https://app-justdoit-api-96157.azurewebsites.net" npm run test:api

# Testy End-to-End UI w trybie Headless (Playwright)
LIVE_APP_URL="https://app-justdoit-web-96157.azurewebsites.net" \
LIVE_API_URL="https://app-justdoit-api-96157.azurewebsites.net" \
npm run test:e2e

# Podglad raportu HTML
npm run test:report
```

W przypadku błędu w CI/CD Playwright automatycznie zapisuje zrzuty ekranu, nagrania wideo i pliki trace publikowane w sekcji **Artifacts** (`playwright-report`).

---

## 8. Struktura repozytorium

```text
merito-pz-justdoit-app/
├── .github/workflows/      # Potoki CI/CD (TruffleHog, Trivy, OIDC Deploy, E2E)
├── backend/                # REST API (Node.js 22 LTS + Express + PostgreSQL)
├── frontend/               # Aplikacja SPA (React + Vite + edge-guard.js)
├── config/terraform/       # Infrastruktura jako kod (IaC dla Microsoft Azure)
├── tests/                  # Testy integracyjne (Supertest) i E2E (Playwright)
├── .env.example            # Skonsolidowany szablon zmiennych srodowiskowych
├── .gitignore              # Reguly wykluczen (Clean Repository)
└── README.md               # Kompleksowa dokumentacja i diagram Mermaid.js
```
