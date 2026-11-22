# Compilar desde el código

Necesitas Xcode 27 (y [XcodeGen](https://github.com/yonaskolb/XcodeGen) solo si cambias `project.yml`).

```bash
git clone https://github.com/fbonnemaison/SkiFlow.git
cd SkiFlow
open SkiFlow.xcodeproj
```

- Tests: `xcodebuild test -project SkiFlow.xcodeproj -scheme SkiFlow -destination 'platform=macOS'`
- DMG de una versión (Release, firma ad hoc, en `dist/`): `scripts/build-dmg.sh 1.1.0`
- Al subir una etiqueta `vX.Y.Z`, el workflow **Release** pasa los tests, crea el DMG y lo publica.

Más detalles (argumentos de lanzamiento para probar las criaturas, estructura del proyecto) en el [README](https://github.com/fbonnemaison/SkiFlow#compilar-desde-el-código).
