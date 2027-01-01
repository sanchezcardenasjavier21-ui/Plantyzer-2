# Plantyzer

## Compilar sin instalar nada (GitHub)
1. Crea un repositorio y sube TODO el contenido de esta carpeta, incluida `.github`.
2. Pestaña Actions > build > espera a que termine y descarga el artefacto de tu sistema.

## Compilar en tu equipo
Necesitas CMake, Git y Visual Studio 2022 (C++) en Windows, o Xcode en macOS.

    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build --config Release

## Instalar
- Windows: copia `Plantyzer.vst3` a `C:\Program Files\Common Files\VST3`
- macOS: cópialo a `/Library/Audio/Plug-Ins/VST3`. Si macOS lo bloquea:
  `xattr -cr /Library/Audio/Plug-Ins/VST3/Plantyzer.vst3`
- FL Studio: Options > Manage plugins > Find installed plugins.

## Uso
Carga un sample (máx. 5 s). C5 en FL Studio (nota MIDI 60) suena al tono original.
Brote 1-8: variaciones. RECLONAR: vuelve al clon fiel y genera brotes nuevos.
"Original" mezcla el sample real con el clon (útil en percusión).
