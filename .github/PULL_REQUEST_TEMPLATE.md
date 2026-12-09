<!-- Generated from erdrako/linqora-project. -->
<!-- Do not edit directly. -->
<!-- Policy: secure-pull-request-template -->
<!-- Version: 1 -->
<!-- Source commit: 021c168 -->
<!-- Content hash: 9ddc187e262b1f42 -->

## Resumen

## Alcance

## Validacion Y Evidencia

- [ ] Ejecute los tests y gates proporcionales al cambio; detallo comandos/runs.
- [ ] No interprete un scanner omitido, fallido o inaccesible como limpio.
- [ ] Si hay deploy, adjunto ambiente, commit y smoke/rescan remoto.

## Revision De Seguridad

- [ ] Revise impacto en auth/autorizacion, tenant, datos/PII, secretos, logs,
      dependencias, CI, infraestructura y superficies publicas, o explique N/A.
- [ ] Modele abuso y agregue tests cuando el cambio expone una operacion
      sensible, costosa o privilegiada, o explique N/A.
- [ ] No agregue secretos ni datos sensibles a codigo, fixtures, logs o docs.
- [ ] Si corrige un hallazgo, enlace su ID y documente causa, correccion,
      prevencion, prueba de no regresion y riesgo residual, o explique N/A.

## Deploy, Rollback Y Monitoreo

## Impacto En Fuentes De Verdad

- [ ] Actualice contratos, ADR/runbook, registro de hallazgos y/o
      `docs/PROJECT_STATUS.md` cuando corresponda.

## Pendientes, Riesgos Y Excepciones

Indicar owner, control compensatorio, aprobador y expiracion para toda
excepcion. Un pendiente de seguridad no se considera resuelto por quedar fuera
del PR.
