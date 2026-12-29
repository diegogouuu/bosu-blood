# Bosu Blood

Port paralelo de Bosu hacia el lenguaje Blood.

## Estado

La migración comienza por el dominio: rutinas, categorías, ejercicios y referencias locales. La aplicación original GTK sigue siendo la versión funcional mientras se valida el toolchain y la biblioteca `ui` de Blood.

## Próximos cortes

1. Validar `main.blood` con `blood check` y `blood test`.
2. Migrar el almacenamiento JSON y la compatibilidad con los datos existentes.
3. Construir la ventana principal Blood: Hoy, Progreso y Cuerpo.
4. Añadir el menú `⋮` con Referencias, Preferencias y Ayuda.
5. Implementar Referencias con añadir, abrir, quitar y estado de archivo.
6. Migrar pruebas de dominio antes de retirar Rust/GTK.

## Comandos

```sh
blood check
blood test
blood run
```

El entorno actual todavía no tiene el ejecutable `blood` y no pudo descargarlo porque la red de la sesión no resuelve `blood-lang.org`.
