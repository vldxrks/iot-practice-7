# Практична робота 7: Обробка та аналіз IoT-даних в openHAB

# Рукасов Владислав Ік-42

## Мета
Налаштувати RRD4j Persistence, віртуальні датчики температури й вологості (3 кімнати), правила обробки даних (середнє, мін/макс, середнє за годину, детекція аномалій >5 °C) та sitemap з графіками.

## Структура
```
docker-compose.yml
conf/
  services/addons.cfg          # встановлення RRD4j
  items/sensors.items          # датчики, групи, результати обробки
  persistence/rrd4j.persist    # збереження в локальну БД RRD4j
  rules/processing.rules       # симуляція, статистика, аномалії
  sitemaps/iot.sitemap         # інтерфейс з графіками
```

## Запуск
```bash
docker compose up -d
docker logs -f openhab          # дочекатись завершення старту (1-3 хв)
```
Відкрити http://localhost:8080, створити адміністратора, обрати Basic UI → sitemap **iot**
(`http://localhost:8080/basicui/app?sitemap=iot`).

## Що реалізовано
| Вимога | Реалізація |
|---|---|
| RRD4j addon | `conf/services/addons.cfg` (`persistence = rrd4j`) |
| Датчики (3 кімнати) | `Temp_*`, `Hum_*` — Number items, значення генерує правило кожну хвилину (випадкове блукання) |
| Збереження в RRD4j | `rrd4j.persist`: `everyChange` + `everyMinute` + `restoreOnStartup` для групи `gRRD*` |
| Середнє, мін/макс | правило *Compute avg min max* → `Temp_Avg`, `Temp_Min`, `Temp_Max`, `Hum_Avg` |
| Середня за годину | правило *Hourly aggregation*: `averageSince(now.minusHours(1), "rrd4j")` |
| Детекція аномалій >5 °C | *Detect temperature jump* (стрибок значення) і перевірка різниці між кімнатами (`Temp_Spread`) |
| Sitemap з графіками | `iot.sitemap`: Chart period=h та period=D |

## Перевірка роботи
1. Через 3-5 хв `Temp_*` оновлюються, на графіках з'являються лінії (RRD4j накопичує дані).
2. Через ~1 хв після старту заповнюються `Temp_*_Hour`.
3. Натиснути перемикач **«Симулювати стрибок температури»** → `Kitchen` +7.5 °C → `Anomaly_Alarm = ON`, зростає `Anomaly_Count`, у `openhab.log` запис рівня WARN:
   ```bash
   docker logs openhab 2>&1 | grep anomaly
   ```
4. Дані RRD4j: `userdata/persistence/rrd4j/*.rrd`.

## Декларація використання ШІ
- **Інструмент ШІ:** Claude (Anthropic)
## Помилка запуску: порт 8080 зайнятий

**Повідомлення:**
```
Bind for 127.0.0.1:8080 failed: port is already allocated
```

**Причина.** Порт 8080 на хості вже використовував інший процес або контейнер, тому Docker не зміг опублікувати порт openHAB.

**Розв'язання.** Змінив зовнішній порт на 8081 (всередині контейнера openHAB і далі слухає 8080):
```bash
docker compose down
sed -i '' 's/"8080:8080"/"8081:8080"/' docker-compose.yml
docker compose up -d
```
Інтерфейс: `http://localhost:8081/basicui/app?sitemap=iot`

## Також ШІ допоміг з оформленням та написанням файлу README.md