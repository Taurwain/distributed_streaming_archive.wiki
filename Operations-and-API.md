# Эксплуатация и API

Фактическое описание запуска, параметров, контракта API, метрик и ограничений прототипа на 18 декабря 2026 года. Основано на `README.md`, `api/README.md`, `api/openapi.yaml` (версия 1.1.0), `deploy/*.yaml`, `Makefile`, `scripts/` и коде `internal/control`, `internal/cluster`, `cmd/delivery`.

## Запуск стенда

Требуется подготовленный Linux x86_64 с Docker, kubectl, Go 1.24+, GNU Make, Bash, Python 3.11+ (Pycairo, NumPy), FFmpeg с libx264, FFprobe, шрифты Noto Sans и Noto Sans Mono, curl, tar, OpenSSL, util-linux. Первая загрузка образов, k3d, MediaMTX и hls.js требует интернета; пакеты Go включены в `vendor/`. Для диагностики: `source scripts/env.sh`, затем `kubectl -n archive get deploy,hpa,pvc` (выделенный контекст `k3d-vlass`).

| Команда | Назначение |
| --- | --- |
| `make up` | Поднять/возобновить кластер, собрать и развернуть сервисы, пробросить порт |
| `make status` | Показать состояние стенда и адрес интерфейса |
| `make stop` | Остановить публикацию, проброс и кластер, сохранив тома |
| `make rebuild` | Пересобрать образы после изменений в Go или `web/` |
| `make session` | Короткая 20-секундная публикация с автоматической регистрацией в каталоге |
| `make check` | Автономные проверки и `go vet` (`scripts/verify.sh`) |

После `make up` интерфейс доступен на **http://127.0.0.1:18080/**. В интерфейсе: каталог из 12 карточек, плеер hls.js, статус и реплики, запуск демо-нагрузки (30 виртуальных зрителей на 90 с, максимум 60, только для `a`/`b`/`c`; остановка раньше), вкладка «Прямой эфир», кнопка «Сохранить 20 с эфира», список «Эфиры», перемотка сохранённых записей. Для охлаждения нужно остановить воспроизведение и нагрузку: в демо после последнего сегмента до освобождения подов проходит около 75 с.

`.local/` содержит секреты, kubeconfig, журналы, тестовые видео и инструменты и не коммитится. Внешняя публикация отключена; операторский API доступен через `kubectl port-forward` (в демо `scripts/forward.sh` пробрасывает `service/control 18080:8080`).

## Прямой эфир и запись

| Компонент / порт | Назначение |
| --- | --- |
| `scripts/live.sh start / status / stop` | Запуск синтетического эфира «Вектор», MediaMTX v1.22.1 и обработчика `sessiondemo`; логи и PID в `.local/live/` |
| `127.0.0.1:18888` | HTTP MediaMTX: HLS/LL-HLS `http://127.0.0.1:18888/live/index.m3u8`, локальная страница `/live/`, SRT-путь `/live-srt/` |
| `127.0.0.1:11935` | RTMP-приём MediaMTX; публикация на путь `live` (постоянный эфир) или `session` (ограниченная публикация для архивации) |
| `127.0.0.1:18890/UDP` | SRT-приём MediaMTX (проверка `live/srt-smoke.sh`, путь `live-srt`) |
| `127.0.0.1:18889`, `18189/UDP` | Временный второй MediaMTX для пробы WebRTC/WHEP и ICE (только на время `node live/webrtc.cjs`) |
| `scripts/session.sh <секунды>` (1–3599) | Ограниченная публикация из `live` на путь `session`; копирует H.264 через FFmpeg и ждёт квитанцию обработчика |
| `scripts/check-session.py` | Браузерный сценарий сохранения 20 с эфира и проверки записи |
| `scripts/check-long-replay.py <id>` | Проверка сохранённой записи: прогрев, все файлы по SHA-256, перемотка в Chromium |

Постоянный эфир `live` автоматически не сохраняется; кнопка в плеере или `make session` создаёт отдельную публикацию `session`. После завершения публикации MediaMTX закрывает fMP4, обработчик Go собирает HLS VOD (`index.m3u8`, `segNNN.ts`, постер), проверяет файлы на origin и регистрирует запись `replay-<16 hex>` в `COLD` (ID — первые 16 hex цифр SHA-256 исходного MP4).

Для повторения опытов: дождаться `COLD`, запускать опыты по одному, использовать новый каталог результатов. Примеры команд: `scripts/pilot.py`, `scripts/smoke.py --restart`, `node live/measure.cjs 45 3`, `node live/webrtc.cjs`, `node live/compare.cjs smoke <dir>`, `scripts/lab.sh`, `python3 scripts/compare.py ...`, `python3 scripts/analyze-series.py`.

## Параметры `control`

| Переменная | По умолчанию / демо | Назначение |
| --- | --- | --- |
| `DATABASE_URL` | из Secret `app/url` | Подключение к PostgreSQL 15; миграции `migrations/*.sql` встроены и применяются при старте под транзакционной блокировкой |
| `OPERATOR_TOKEN` | из Secret `app/token` | Bearer-токен операторских запросов |
| `ORIGIN_DIR` | `/origin` | Каталог исходных HLS-файлов, `registration.json`, постеров |
| `WEB_DIR` | `/web` | Каталог статических файлов интерфейса и постеров фикстур |
| `DELIVERY_IMAGE` | `archive-delivery:demo` | Образ подов выдачи |
| `MODE` | `dynamic` (в `deploy/control.yaml`) | `dynamic` — HPA 1–3; `static` — 3 реплики без HPA. Смена режима требует перезапуска control; активные записи переводятся в охлаждение и прогреваются заново |
| `IDLE_SECONDS` | 180 по умолчанию; 75 в демо и `deploy/control.yaml`; 180 в V-10 | Время неактивности до начала охлаждения |
| `HPA_RPS` | 5 в демо; 6 в V-10 | Цель HPA `AverageValue` — запросов сегментов/с на под |
| `HPA_WINDOW` | 20 в демо; 120 в V-10 | `scaleDown.stabilizationWindowSeconds` |

Политика задаётся при старте (env), изменяется перезапуском; `PUT /api/admin/policy` отсутствует. Неизменяемые константы политики (`internal/control/store.go`): `MaxVideos=12`, `MaxActive=3`, `Lease=60`, `Timeout=120`, `Attempts=3`, `Min/Max=1–3` (в `static` Min=3). Места в каталоге: `a`, `b`, `c` закреплены, ещё 9 — под `replay-[0-9a-f]{16}`; старые карточки с другими ID сохраняются и занимают места из девяти. При переполнении регистрация возвращает 409, автоматического вытеснения нет. Слот активной записи занимается с начала `WARMING` до подтверждённого удаления ресурсов (включая очистку при `ERROR`); при `503 ACTIVE_LIMIT` запрос не ставится в очередь, нужно повторить `prepare`/`retry` после `Retry-After`.

## Контракт API

Полная схема — `api/openapi.yaml` (1.1.0) и `api/README.md`. Авторизация оператора: `Authorization: Bearer <token>`.

| Метод и путь | Доступ | Результат |
| --- | --- | --- |
| `GET /api/videos` | зритель | Каталог карточек (до 12): `id`, `title`, `duration_seconds`, `state`, `available`, `playback_url`, `status_url`, `desired`, `ready`, `rps`, `mode`, `error_code` |
| `POST /api/videos` | оператор | Регистрация по `registration.json`; 201 новая, 200 идентичный повтор, 409 конфликт ID или переполнение каталога, 400 ошибка полей/файлов/сумм, 401 без токена |
| `GET /api/videos/{id}` | зритель | Карточка записи |
| `GET /api/videos/{id}/status` | зритель | `state`, `available`, `playback_url` при готовности, публичный `error_code` |
| `POST /api/videos/{id}/prepare` | зритель | 200 с `playback_url` для `HOT`; 202 с `status_url` и `Retry-After` для `COLD`/`WARMING`/`COOLING`; 503 с `error_code` и `status_url` для `ERROR` или при `ACTIVE_LIMIT`; идемпотентен |
| `GET /api/admin/videos/{id}` | оператор | Причина состояния, операция, попытки, desired/ready, применённая политика |
| `POST /api/admin/videos/{id}/retry` | оператор | 202 на принятую новую попытку из `ERROR`; 409 для несовместимого состояния; 401 без токена |
| `GET /api/admin/policy` | оператор | Версия и применённая политика; изменения через HTTP нет |
| `GET /media/{id}/{file}` | зритель | Шлюз проверяет размер и SHA-256 всего объекта до отправки, поддерживает Range; отдаёт через Kubernetes Service `delivery-<id>`; при отсутствии готовой выдачи — 404/503 |
| `GET /posters/{id}.jpg` | зритель | Постер записи (JPEG до 4 МиБ) без прогрева; для фикстур — из `WEB_DIR/posters` |
| `GET /healthz`, `GET /readyz` | инфраструктура | Живость процесса и готовность компонента |
| `GET /metrics` | внутренний контур | Метрики Prometheus без секретов |
| `GET/POST /api/demo/load` | зритель/UI | Просмотр и запуск/остановка демонстрационной нагрузки (30 виртуальных зрителей на 90 с, только `a`/`b`/`c`) |

Ошибки: `{ "code": "...", "message": "...", "request_id": "..." }`. В публичном ответе нет stack trace, внутренних адресов и секретов. `ERROR` не возвращается как успешная подготовка до операторского `retry`.

## Состояния и жизненный цикл

| Состояние | Условие входа | Что происходит |
| --- | --- | --- |
| `COLD` | Регистрация или завершение охлаждения | Ресурсов выдачи нет, файлы только на origin |
| `WARMING` | `prepare` из `COLD`/`COOLING` или `retry` | Создаются Deployment и Service `delivery-<id>`; под копирует файлы в `emptyDir` и проверяет SHA-256; контроллер ждёт Ready и читает плейлист через Service. До 3 попыток с backoff 5 и 10 с, таймаут 120 с |
| `HOT` | Плейлист успешно прочитан через Service | В `dynamic` HPA управляет 1–3 репликами; обновляется активность. В `static` работают 3 реплики. Простой дольше `IDLE_SECONDS` при истёкшем lease, отсутствии активных запросов и свежих метриках → `COOLING`. Потеря всех Ready-подов → `WARMING` |
| `COOLING` | Простой/смена режима | Удаляются HPA и Deployment, ожидается desired/ready = 0. Новый запрос до начала удаления отменяет охлаждение; после начала — планирует повторный прогрев. Завершение → `COLD` |
| `ERROR` | Исчерпаны попытки или таймаут | Причина и `error_code` сохраняются, ресурсы подчищаются; нужен `POST .../retry` |

`activation`/lease: после готового `prepare` запись не охлаждается 60 с. Показатель активности — `prepare`, выдача манифеста или сегмента; чтение каталога и опрос статуса активность не продлевают. В `dynamic` отсутствие чтений `/metrics` control более 60 с блокирует охлаждение (защита от устаревших метрик); в `static` используется локальная активность шлюза. Эта проверка не обнаруживает отдельный сбой адаптера Custom Metrics API.

При SIGTERM под выдачи снимает readiness и ещё 5 с отвечает по старому маршруту, затем до 20 с завершает активные передачи (`terminationGracePeriodSeconds: 30`). Reconcile-цикл раз в секунду сверяет состояние PostgreSQL с фактическими Deployment/Service/HPA, создаёт недостающее, продолжает удаление и подключает HPA после Ready. После рестарта control занятые слоты восстанавливаются по операциям PostgreSQL; если `MODE` изменился, активные записи перепрогреваются в новом режиме.

## Метрики и HPA

| Метрика | Источник | Смысл |
| --- | --- | --- |
| `archive_segment_requests_total{video_id}` | `/metrics` control | Счётчик GET-запросов сегментов через шлюз (не плейлист и не статусы) |
| `archive_media_errors_total{video_id}` | `/metrics` control | Ошибки выдачи |
| `archive_media_bytes_total{video_id}` | `/metrics` control | Переданные байты |
| `archive_media_duration_seconds_sum{video_id}`, `archive_media_active{video_id}` | `/metrics` control | Длительность и активные запросы |
| `archive_desired_replicas{video_id}`, `archive_ready_replicas{video_id}` | `/metrics` control | Желаемые и готовые реплики |
| `delivery_segments_total`, `delivery_bytes_total` | `/metrics` пода выдачи | Локальные счётчики отданных сегментов и байт |

Prometheus (`deploy/metrics.yaml`, `scrape_interval: 3s`, retention 12h) собирает control и endpoints сервисов `delivery-.+`; relabel превращает `video_id` в `service=delivery-<id>`. prometheus-adapter v0.12.0 (`metrics-relist-interval=10s`, `metrics-max-age=1m`) публикует Object-метрику Service `archive_segment_rps`:

```text
sum(rate(archive_segment_requests_total{service!="",namespace="archive"}[15s])) by (service)
```

HPA (`autoscaling/v2`, min 1, max 3, `AverageValue` = `HPA_RPS`) делит суммарную скорость на число подов. При отсутствии метрики HPA показывает `unknown` и не уменьшает реплики. UI показывает последние 10 секундных корзин запросов для карточки.

## Проверки

- `make check` — автономные проверки и `go vet`.
- Тесты control с PostgreSQL: задать `CONTROL_TEST_DATABASE_URL` на локальную тестовую БД с правом создавать схемы и выполнить `go test -race -count=1 ./internal/control` (тест создаёт и удаляет отдельную схему, Kubernetes и Service моделируются).
- Сборка control: `CGO_ENABLED=0 go build -mod=vendor -o /tmp/archive-control ./cmd/control`.
- Результаты проверок и ограничения: [результаты экспериментов](Experiment-Results), [план проверки](Validation-Plan), [функциональные требования](Functional-Requirements), [нефункциональные требования](Nonfunctional-Requirements).
