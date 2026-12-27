<!--
SPDX-FileCopyrightText: 2026 CodeFusion SpA
SPDX-FileCopyrightText: 2026 SharpEmu Emulator Project
SPDX-License-Identifier: Apache-2.0

Adapted for codefusion-repo/sharpemu on 2026-07-17.
-->

# Agente de terminal

Antes de actuar, recupera y aplica el único documento central de `codefusion-repo/project-os-v3`, `PROJECT_OS.md`.

Ejecuta `luchtar --methodology` y comprueba que la lectura verificada termine correctamente y muestre el SHA central. Si dispones de `methodology_context()`, puedes usar su respuesta completa para la misma revisión. Sin instalación, verifica el archivo en la revisión integrada aplicable del repositorio canónico.

Si no puedes verificar la procedencia y la revisión, detén las mutaciones e informa el motivo.

## Notas técnicas del proyecto

SharpEmu se distribuye bajo GPL-2.0-or-later. Los archivos nuevos deben cumplir REUSE. Usa fuentes públicas, trabajo independiente o técnicas de sala limpia. Excluye código propietario, firmware, claves, recursos descifrados y datos protegidos de juegos.
