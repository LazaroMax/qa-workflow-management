# Plan de Pruebas

## Objetivo

Validar el correcto funcionamiento del módulo de registro y transferencia de fondos de la aplicación ParaBank mediante pruebas automatizadas E2E y manuales.

## Alcance

- Registro de nuevos usuarios
- Validación de campos obligatorios
- Login con credenciales válidas e inválidas
- Transferencia de fondos entre cuentas

## Estrategia

| Tipo de prueba | Herramienta | Responsable |
|---|---|---|
| E2E automatizada | Cypress | LazaroMax |
| API | Cypress | LazaroMax |
| Manual exploratoria | — | LazaroMax |

## Casos de prueba

| ID | Descripción | Prioridad | Estado |
|---|---|---|---|
| TC-001 | Verificar registro con datos válidos | Alta | Pasó |
| TC-002 | Verificar registro con usuario existente | Alta | Pasó |
| TC-003 | Verificar login con últimas credenciales | Media | En progreso |

## Criterios de salida

- 100% de casos críticos (Alta prioridad) ejecutados
- 0 defectos bloqueantes abiertos

## Entorno

- Aplicación bajo prueba: ParaBank (https://parabank.parasoft.com)
- Navegador: Chrome 149
- Framework: Cypress 13.6.1