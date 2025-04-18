# YUAI 3D режим — Технический отчёт

## 1. Архитектура системы

- **Ядро**: Rust + Bevy ECS + встроенная СУБД (YUAIDB)
- **Сервер**: асинхронный, мультипротокольный (QUIC, WebRTC, HTTP/3)
- **Сетевые адаптеры**: гибко подключаемые модули (WebSocket, QUIC, и др.)
- **База данных**: DashMap + WAL + TTL + JOIN cache
- **Конфигурация**: динамически обновляемая `config.toml` + CLI + hot-reload

## 2. Мультимодельность: режимы и цели

- Headless Server: управление сценами, логикой, физикой
- GUI Client: 3D клиент с рендерингом сцен и UI на Bevy
- CLI Console: консольное управление, dev tools, диагностика
- Dynamic Routing: монолитные и модульные маршруты через `routing.rs`
- Опциональные режимы: WebAssembly-клиент (планируется), Mobile/WebView контейнеры

## 3. Редактор контента

- Вся сцена редактируется в едином ECS-пространстве, без разделения на режимы. Режим — это лишь фильтр отображения и инструментов.
- Экспорт — это не выбор элементов, а **интерпретация всей сцены** в целевой формат.
  - `.svg` — векторизация 2D, UI и текста (с упрощением/игнорированием 3D)
  - `.png`, `.jpg` — offscreen-рендер сцены с учётом освещения, камер, эффектов
  - `.webm`, `.mp4` — запись камеры, анимаций, аудио, интерфейсов (катсцены)
  - `.glb` — объекты и сцена в 3D (mesh + transform + материал + hierarchy)
  - `.rpk` — упаковка ассетов, логики и контента в исполняемый модуль
- Парсинг сцены осуществляется в модуле `scene_interpreter.rs` и может трансформировать ECS в нужную структуру.
- Возможность экспортировать не только "что выбрано", но и любую камеру, Viewport, слой (`RenderTarget`, `SceneView`) — аналог "рендера Blender".
- Недоступные или несовместимые компоненты: игнорируются, упрощаются или заменяются placeholder'ами.
- Универсальный формат хранения: `SceneDocument` — сериализованное ECS-представление с типизированными компонентами, мета-данными и связями.
- Экспорт через систему `SceneExporter` с возможностью подключать кастомные форматы и цепочки трансформаций.

## 4. Графические возможности

- PBR (BaseColor, Normal, Roughness, Emissive, Metallic)
- Кастомные материалы и шейдеры на `wgsl`
- Поддержка HDR, Tone Mapping, Bloom, CSM Shadows, SSAO
- Raymarching через Fullscreen WGSL
- Поддержка raytracing через raw WGPU (`StorageBuffer`, `AccelerationStructure`)
- Поддержка текстурных анимаций, параллакса, постэффектов
- Импорт: `.glb`, `.gltf`, `.obj`, `.png`, `.jpg`, `.webp`, `.basisu`
- Экспорт: `.glb`, `.svg`, `.rpk`, `.png`, `.webp`

## 5. Анимация и режиссура

- `AnimationPlayer`, tweening, skeletal и morph animation
- Timeline-плагины: `Clip`, `Track`, `Event`, `KeyFrame`, `BlendTree`
- Поддержка состояний `cutscene`, `dialogue`, `interactive camera`
- Анимация UI и взаимодействия, мультитрековые действия
- Интеграция с `bevy_tweening`, `bevy_anim`, `bevy_tracked_camera`

## 6. Игровая логика и физика

- ECS-first структура: `AppState`, `GameMode`, `EditorMode`
- Состояния: `Menu`, `Editor`, `Play`, `Cutscene`, `Paused`, `Multiplayer`
- Physics: `bevy_rapier3d` + `Collider`, `RigidBody`, `Forces`, `Joints`, `Sensors`
- Логика: FSM, BehaviorGraph (в разработке), и событийная система
- Навигация: `A*`, `NavMesh`, custom `path_follow`
- Custom scripting: `.rpk`, `.scene`, внешние скрипты через YuaidJS и AI-интерфейсы

## 7. Сеть и безопасность

- QUIC: основа сетевого стека, поддержка 0-RTT reconnect, stream/bidirectional
- WebRTC: зеркалирование сцены, передача голоса, P2P связи между клиентами
- HTTP/3: запрос ассетов, API-интерфейсы, UI-интеграция
- JWT auth, IP-trust logic, KGB (Karma Guardian Balancer) — внутренняя система фильтрации
- RateLimit: гостевой режим, белый и чёрный список, лимит по чанкам и трафику

## 8. База данных (YUAIDB)

- Хранилища: `players`, `chunks`, `world_templates`, `user_worlds`, `session_log`, `scene_cache`
- Индексы: TTL + автоочистка, ID + группировка, сортировка по времени
- JOIN Cache: объединение `chunk_objects` и `player_session`
- WAL: write-ahead log + snapshot restore, безопасный recovery
- Поддержка бинарной сериализации и валидации схемы

## 9. Производительность и масштабируемость

### Тестовая платформа:
- CPU: Intel Xeon Gold 16-core (32 thread)
- RAM: 32GB ECC DDR4
- Диск: NVMe 4.0, 7000MB/s
- GPU (серверная сборка): NVIDIA Tesla V100 / RTX A6000 (по опции)

### Потенциал:
- Игроков одновременно: 2000+ в одной сцене (AOI оптимизация, QUIC grouping)
- Поддержка многомировых инстансов, шардов
- Размер мира: 4096x4096 км, разбитых на чанки (64x64), с LOD-механикой
- Активных сущностей: 50k+ в tick при мультипоточном ECS
- Рендер: 120 FPS на RTX 4090, 60 FPS на Tesla (offline)
- Поддержка динамической подгрузки ассетов и чанков

## 10. Экспорт, интеграции и форматы

- Экспорт (в зависимости от активного режима): `.scene.json`, `.rpk`, `.glb`, `.svg`, `.png`, `.map`, `.baked_frame`, `.ui.json`
- Импорт: `.glb`, `.gltf`, `.svg`, `.json`, `.rpk`, `.shader`, `.soundtrack`, `.ai-script`
- Интерфейсы: WebSocket, QUIC, WebRTC, JSON API
- Интеграции: AI через socket/REST: OpenAI, Local Model, CUDA TensorRT pipeline
- Расширение: поддержка `.rpk`-модулей, dynamic mods, `editor_plugin.rs`

## 11. Поддержка искусственного интеллекта (AI)

- Подключаемые модели inference на сервере (через CUDA, ONNX, TensorRT)
- Возможность использовать локальные модели (`gemma`, `deepseek`, `phi`, `llava`)
- Использование AI для генерации сцен, подсказок, автосценариев, диалогов
- Встроенные ассистенты: `AutoDesigner`, `ScriptPilot`, `SceneNarrator`

## 12. Конкуренция с AAA-движками

| Компонент        | YUAI Engine        | Unreal Engine / Unity          |
|------------------|--------------------|-------------------------------|
| Язык             | Rust (безопасный)  | C++ / C# (low-level/manual)   |
| Архитектура      | ECS + модульная    | ООП + Blueprint / GameObject |
| Редактор         | Figma+Blender в одном | Раздельные тулзы           |
| Импорт/Экспорт   | универсальные форматы | поддержка .fbx / .unity     |
| Мультиплеер      | QUIC/WebRTC встроены | требуется плагин или 3rd party |
| AI               | встроенная локальная и внешняя | сторонние решения     |
| Сборка           | один бинарник      | крупная структура проекта     |

## 13. Применение

- MMO / sandbox / метавселенные
- Инструменты редактирования контента, обучения и создания ассетов
- Платформы для редакторов (level design, pixel editor, UI tools)
- Образовательные 3D/2D-среды
- Low-code/no-code сборщики приложений с логикой и экспортом

---

© 2025 YUAI Systems — Архитектура Вселенных в одном бинарнике
