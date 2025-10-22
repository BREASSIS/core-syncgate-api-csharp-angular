# 🔗 SyncGate API

[![Build Status](https://img.shields.io/github/actions/workflow/status/<usuario>/core-syncgate-api-csharp-angular/build.yml?branch=main)](https://github.com/<usuario>/core-syncgate-api-csharp-angular/actions)
[![Coverage](https://img.shields.io/codecov/c/github/<usuario>/core-syncgate-api-csharp-angular)](https://codecov.io/gh/<usuario>/core-syncgate-api-csharp-angular)
[![License](https://img.shields.io/github/license/<usuario>/core-syncgate-api-csharp-angular)](LICENSE)
[![Angular](https://img.shields.io/badge/Angular-16-red)](https://angular.io/)
[![.NET](https://img.shields.io/badge/.NET-9.0-blue)](https://dotnet.microsoft.com/)

---

## 🚀 Overview

**SyncGate API** é um **gateway de sincronização e integração fullstack**, projetado para:

- Integrar **múltiplos serviços internos e externos**  
- Expor APIs RESTful seguras e observáveis  
- Fornecer **front-end Angular 16** para visualização e administração  
- Garantir **resiliência, logging, métricas e monitoramento**  
- Suportar **event-driven workflows** via EventHubX e CloudFlow Orchestrator  

Ideal para arquiteturas **microservices e event-driven**, onde confiabilidade e visibilidade são essenciais.

---

## 🏗 Architecture

```mermaid
graph TD
    AngularUI[Angular Frontend] -->|REST / WebSockets| API[SyncGate C# / .NET]
    API -->|Integrates| Services[Internal & External Services]
    API -->|Event-driven| EventHubX[EventHubX / GoBridge]
    API -->|Workflows| CloudFlow[CloudFlow Orchestrator]
    API -->|Secrets & Config| CoreVault[CoreVault]
    API -->|Monitoring| TraceMatrix[TraceMatrix / Prometheus / Grafana]
