# Сборка CommunityShaders (Jiaye 26.10.3) с KIEFX-патчем на GitHub Actions

1. Создай **новый пустой репозиторий** на GitHub (публичный — минуты Actions бесплатны; в приватном Windows-минуты расходуют квоту с множителем).
2. Залей в него содержимое этой папки (`.github/`, `patches/`, `.gitattributes`).
3. Вкладка **Actions** -> `Build CommunityShaders (Jiaye 26.10.3 + KIEFX patch)` -> **Run workflow**.
4. Первая сборка долгая (vcpkg собирает зависимости, ориентировочно 1-2 часа), повторные быстрее за счёт кэша.
5. Готовый `CommunityShaders.dll` — в **Artifacts** завершённого запуска. Оригинальную DLL из Jiaye AIO сохрани перед заменой.

Если шаг `Apply KIEFX patch` падает — пришли лог. Если падает компиляция — пришли хвост лога шага `Build CommunityShaders target`.
