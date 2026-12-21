# Proyecto Integrador — Plataforma de gestión y acceso remoto seguro para robots autónomos, SALUS

Universidad Católica de Córdoba · Facultad de Ingeniería · Ingeniería en Sistemas

## Integrantes
- López, Franco Javier
- Morini, Germán

## Descripción
SALUS es un robot autónomo de patrullaje de Seguridad Autónoma que se monitorea y controla mediante Cockpit.
El proyecto propone una plataforma centralizada para gestionar, monitorear y controlar múltiples robots SALUS
de forma remota, administrando usuarios, permisos, misiones de navegación y facturación, sin requerir una VPN
del lado del cliente, junto con mejoras en la navegación autónoma.

## Cronograma
Gantt del proyecto en Jira: https://salus-anteproyecto.atlassian.net (proyecto SALUS, vista Cronograma).

## Estructura del repositorio
- `docs/` — anteproyecto, informes y documentación técnica.
- `plataforma/` — servicio central (identidad, autorización, relé de video y señalización, facturación).
- `cockpit/` — adaptaciones de Cockpit para múltiples robots.
- `navegacion/` — mejoras de navegación autónoma sobre ROS 2.
