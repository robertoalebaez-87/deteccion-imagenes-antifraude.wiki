# Modelo y evaluación

## Modelo base

| Campo | Valor |
|---|---|
| Modelo | `king1oo1/deepfake-model` (DeepGuard) |
| Arquitectura | SigLIP 2 (Vision Transformer), `transformers` + PyTorch |
| Licencia | Apache-2.0 (compatible con MIT del proyecto) |
| Entrada | Imagen RGB de 224x224 procesada por `AutoImageProcessor` |
| Salida | Clases Real/Fake; score agregado en `[0, 1]` |
| Uso | Priorizar la revisión humana; no emite veredicto de fraude |

Documentación completa: [docs/model-card.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/model-card.md).

## Decisión operativa

- `score = P(fake)` en `[0, 1]`.
- `label = fake` si `score >= tau`; por defecto `tau = 0.5`.
- `low_confidence = max(probabilidad) < 0.6`.
- La decisión del caso (Real/Fake) es humana y se guarda aparte del resultado del modelo.
- La explicación solo usa señales respaldadas (score, umbral, confianza, metadatos, forense y detectores); nunca inventa hallazgos.

## Evaluación congelada

`scripts/evaluate.py` calibra el umbral solo sobre validación (buscando `Recall Fake >= 0.70` y `FPR Real <= 0.05`) y evalúa test una vez en `reports/test_frozen.json`. Requiere `data/splits_manifest.json` y un archivo de scores.

**Última evaluación congelada publicada: no concluyente.** El reporte actual usa solo 3 casos, por lo que ningún porcentaje mide desempeño real; la plataforma lo marca como muestra insuficiente por debajo de 30 casos. El umbral operativo de `config/threshold.yaml` se mantiene en `0.5`.

Las métricas reportadas por el autor del modelo (Accuracy 78.5 %, AUC > 0.86, F1 ~0.78) no son una medición independiente de este proyecto.

## Respaldo externo (opt-in)

El modelo local es la fuente primaria. El respaldo MaaS (`shoaibliaqat/deepfake-detector-api-v2`) solo se contacta con `--allow-external` o `external_fallback = true`, requiere el extra `external` y marca el resultado con `source = "external"`. Está deshabilitado por defecto para no enviar imágenes a terceros sin consentimiento.

## Comandos de evaluación

```bash
make dataset    # estandariza y divide Real/Fake en validación/test
make scores     # calcula scores.json (sha256 -> score)
make evaluate   # calibra umbral en validación y evalúa test
```

## Referencias

- [Model card](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/model-card.md)
- [Conjunto de referencia](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/dataset-referencia.md)
- [Inventario de licencias](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/inventario_licencias.md)
- [Verificación de conectividad MaaS](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/qa/check-connectivity.md)
- [[Guia-de-uso|Guía de uso]]
- [[Home]]
