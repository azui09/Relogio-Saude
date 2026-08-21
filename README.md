# Relógio de Saúde — Projeto Pessoal

Sistema simulado de smartwatch de saúde, com arquitetura de microsserviços poliglota.

## Arquitetura

- `firmware-ble/` - Simulação do relógio (C + BlueZ), atua como periférico BLE
- `mobile-app/` - app cliente (React Native), atua como central BLE
- `backend-core/` - Backend principal (Spring Boot): CRUD, JWT, gateway
- `data-service/` - Processamento de dados e IA (FastAPI): actigrafia, sono
- `proto/` - Contratos gRPC compartilhados entre backend-core e data-service

## Status

Em desenvolvimento inicial - estrutura sendo montada.
