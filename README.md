# Rust Refactoring Project

Учебный проект: парсинг и фильтрация логов биржевого приложения.  

## Запуск

```bash
cargo test -- --nocapture
cargo test test_all -- --nocapture
cargo run example.log
```

## Сводка исправлений

| # | Проблема | Статус | Где смотреть |
|---|----------|--------|--------------|
| 1 | Лишние `clone()` вместо ссылок | ✅ | [`src/parse.rs#L3-L6`](src/parse.rs#L3-L6), [`src/parse.rs#L395-L408`](src/parse.rs#L395-L408), [`src/parse.rs#L522-L595`](src/parse.rs#L522-L595) |
| 2 | `Rc<RefCell<T>>` там, где хватит ссылок | ✅ | [`src/lib.rs#L40-L57`](src/lib.rs#L40-L57), [`src/main.rs#L66-L68`](src/main.rs#L66-L68) |
| 3 | Циклы вместо итераторов | ✅ | [`src/lib.rs#L46-L57`](src/lib.rs#L46-L57) |
| 4 | `unsafe` без необходимости | ✅ | Удалены `LogIterator`, `RefMutWrapper`, `transmute` (были в старом [`src/lib.rs`](src/lib.rs)) |
| 5 | Singleton без необходимости | ✅ | [`src/parse.rs#L1133-L1137`](src/parse.rs#L1133-L1137), [`src/lib.rs#L52`](src/lib.rs#L52) |
| 6 | Излишняя валидация вместо tight-типов | ✅ | [`src/parse.rs#L30-L50`](src/parse.rs#L30-L50), [`src/parse.rs#L1125-L1128`](src/parse.rs#L1125-L1128) |
| 7 | Дублирование кода вместо дженериков | ✅ | [`src/parse.rs#L807-L809`](src/parse.rs#L807-L809), [`src/main.rs#L55-L56`](src/main.rs#L55-L56) |
| 8 | Trait-объекты вместо дженериков | ✅ | [`src/lib.rs#L40-L44`](src/lib.rs#L40-L44) |
| 9 | Цепочка `if` вместо `match` | ✅ | [`src/lib.rs#L7-L36`](src/lib.rs#L7-L36), [`src/parse.rs#L522-L595`](src/parse.rs#L522-L595) |
| 10 | Enum с вариантом на несколько КБ стека | ✅ | [`src/parse.rs#L632`](src/parse.rs#L632), [`src/parse.rs#L851`](src/parse.rs#L851), [`src/parse.rs#L977`](src/parse.rs#L977) |
| 11 | Паника вместо возврата ошибки | ✅ | [`src/lib.rs#L7-L14`](src/lib.rs#L7-L14) — `ReadMode` enum вместо `u8` + `panic!` |

---

### 1. Лишние `clone()` вместо ссылок

**Было:** трейт `Parser` принимал `String`, комбинаторы `Alt`/`Permutation` клонировали вход при каждой попытке.

**Стало:** парсинг по `&str`, остаток строки — срез без аллокаций.

- Сигнатура трейта: [`src/parse.rs#L3-L6`](src/parse.rs#L3-L6)
- `Permutation` без `input.clone()`: [`src/parse.rs#L395-L408`](src/parse.rs#L395-L408)
- `Alt` через `or_else` (лениво, без клонов): [`src/parse.rs#L522-L595`](src/parse.rs#L522-L595)

---

### 2. `Rc<RefCell<T>>` там, где можно обойтись ссылками

**Было:** `read_log(Rc<RefCell<Box<dyn MyReader>>>, …)` и обёртка для `BufReader`.

**Стало:** `read_log<R: Read>(input: R, …)` — поток передаётся по значению/ссылке, заимствование естественное.

- Сигнатура и тело: [`src/lib.rs#L40-L57`](src/lib.rs#L40-L57)
- Использование в CLI: [`src/main.rs#L66-L68`](src/main.rs#L66-L68)

---

### 3. Циклы вместо итераторов

**Было:** `for log in logs { … collected.push(log) }` с вложенными циклами по `request_ids`.

**Стало:** цепочка итераторов с `filter` / `filter_map` / `collect`.

- [`src/lib.rs#L46-L57`](src/lib.rs#L46-L57)

---

### 4. `unsafe` без необходимости

**Было:** `LogIterator` хранил `RefMut` с `'static` через `unsafe { transmute }`, плюс `Rc` «чтобы не протух».

**Стало:** структура удалена; чтение строк — через стандартный `BufReader::lines()`.

- Текущая реализация чтения: [`src/lib.rs#L45-L57`](src/lib.rs#L45-L57)

---

### 5. Singleton без необходимости

**Было:** `pub static LOG_LINE_PARSER: LogLineParser` с `OnceLock`.

**Стало:** обычный метод `LogLine::parse_line`, парсер собирается при вызове через `Parsable`.

- [`src/parse.rs#L1133-L1137`](src/parse.rs#L1133-L1137)
- Вызов из `read_log`: [`src/lib.rs#L52`](src/lib.rs#L52)

---

### 6. Излишняя валидация вместо tight-типов

**Было:** `if value == 0 { return Err(()) }` после парсинга `u32`.

**Стало:** `NonZeroU32` — ноль отсеивается типом; в `LogLine` сохраняется `u32` через `.get()`.

- Парсер `stdp::U32`: [`src/parse.rs#L30-L50`](src/parse.rs#L30-L50)
- Сборка `LogLine`: [`src/parse.rs#L1125-L1128`](src/parse.rs#L1125-L1128)

---

### 7. Дублирование кода вместо дженериков

**Было:** шесть обёрток `just_parse_asset_dsc`, `just_parse_backet`, `just_user_cash`, …

**Стало:** одна функция `just_parse<T: Parsable>()`.

- [`src/parse.rs#L807-L809`](src/parse.rs#L807-L809)
- Пример в бинарнике: [`src/main.rs#L55-L56`](src/main.rs#L55-L56)

---

### 8. Trait-объекты вместо дженериков

**Было:** `Box<dyn MyReader>`, `LogIterator` с trait object.

**Стало:** `read_log<R: Read>` — мономорфизация по конкретному типу (`File`, `&[u8]` в тестах).

- [`src/lib.rs#L40-L44`](src/lib.rs#L40-L44)

---

### 9. Цепочка `if` вместо одного `match`

**Было:** `READ_MODE_ALL: u8` и цепочка `if mode == … else if … else { panic!(…) }`.

**Стало:** enum `ReadMode` и `match` в `matches_log`; в `Alt` — `or_else` вместо `if let` с `clone`.

- Enum и `match`: [`src/lib.rs#L7-L36`](src/lib.rs#L7-L36)
- `Alt`: [`src/parse.rs#L522-L595`](src/parse.rs#L522-L595)

---

### 10. Enum с «тяжёлым» вариантом на стеке

**Было:** `AuthData([u8; 1024])` inline в `Connect(AuthData)` — ~1 КБ на стеке в варианте enum.

**Стало:** `AuthData(Box<[u8; 1024]>)`, в enum — `Connect(Box<AuthData>)` (указатель вместо массива).

- [`src/parse.rs#L632`](src/parse.rs#L632)
- [`src/parse.rs#L851`](src/parse.rs#L851)
- Маппинг при парсинге: [`src/parse.rs#L977`](src/parse.rs#L977)

---

### 11. Паника вместо возврата ошибки

**Было:** `panic!("unknown mode {}", mode)` при неизвестном `u8`.

**Стало:** тип `ReadMode` — некорректный режим невозможен на уровне типов; отдельная ветка с `panic!` не нужна.

- [`src/lib.rs#L7-L14`](src/lib.rs#L7-L14), [`src/lib.rs#L16-L36`](src/lib.rs#L16-L36)


## API после рефакторинга

```rust
use analysis::{read_log, ReadMode};
use analysis::parse::{just_parse, Announcements};

let logs = read_log(file, ReadMode::All, &[]);
let (_, ann) = just_parse::<Announcements>(input)?;
```
