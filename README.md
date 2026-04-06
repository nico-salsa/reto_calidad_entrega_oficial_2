# Reto QA Performance con K6

Este repositorio contiene solo el entregable de performance con K6 para `automationexercise.com/api_list`.

La parte de automatizacion API con Karate quedo separada en el repo companero `reto_calidad_entrega_oficial`.

## Contenido

- `k6-performance/`
- `docs/performance/`
- `.gitignore`
- `README.md`

## Prerequisitos

- Windows con PowerShell
- `k6`
- Acceso a internet

## Instalacion de k6

```powershell
winget install --id GrafanaLabs.k6 -e --accept-package-agreements --accept-source-agreements
k6 version
& "C:\Program Files\k6\k6.exe" version
```

Si el shell actual no reconoce `k6`, abrir una consola nueva o usar la ruta completa.

## Ejecutar smoke

```powershell
Set-Location "C:\Sofka U\reto_calidad_entrega_oficial_2\k6-performance"
& "C:\Program Files\k6\k6.exe" run scripts\smoke.js
```

## Ejecutar load basico

```powershell
Set-Location "C:\Sofka U\reto_calidad_entrega_oficial_2\k6-performance"
& "C:\Program Files\k6\k6.exe" run scripts\load-basic.js
```

## Resultados

- [k6-performance/results](./k6-performance/results)
- [docs/performance/results-analysis.md](./docs/performance/results-analysis.md)
- [k6-performance/README.md](./k6-performance/README.md)
