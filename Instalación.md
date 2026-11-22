# Instalación

Requiere **macOS 26 o superior**. SkiFlow es gratis y no necesita cuenta.

1. Descarga el último `SkiFlow-<versión>.dmg` de [Releases](https://github.com/fbonnemaison/SkiFlow/releases/latest).
2. Ábrelo y arrastra **SkiFlow** a la carpeta **Aplicaciones**.
3. Ábrelo desde Aplicaciones (la primera vez, sigue los pasos de abajo).

Si quieres comprobar la descarga, junto a cada DMG está su suma SHA-256:

```bash
shasum -a 256 SkiFlow-1.1.0.dmg
```

## Abrir la app por primera vez

SkiFlow se distribuye con **firma ad hoc** y **sin notarizar** (no se usa una cuenta de desarrollador de Apple de pago), así que macOS la bloquea la primera vez:

1. Abre `SkiFlow.app`. macOS dirá que no puede verificar la app: pulsa **OK**.
2. Ve a **Ajustes del Sistema › Privacidad y seguridad**.
3. Baja hasta **Seguridad**, donde aparece un mensaje sobre SkiFlow, y pulsa **«Abrir igualmente»**.
4. Confirma con tu contraseña o Touch ID. A partir de ahí se abre con normalidad.

## Actualizar

Descarga el DMG nuevo y arrastra SkiFlow a Aplicaciones reemplazando la versión anterior. Tus récords y ajustes se conservan. Puede que tengas que repetir el paso «Abrir igualmente».

## Desinstalar

Arrastra SkiFlow de Aplicaciones a la papelera. Los récords y ajustes quedan en `~/Library/Containers/com.appzilla.SkiFlow`; bórrala también si no los quieres conservar.
