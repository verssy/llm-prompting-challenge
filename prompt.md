Промпт начальный для создания первого промпта
------------------------------------------------------------------------------------------------------------------------------------------------
Прочитай задание в ридми и споздай промпт в промт.md

------------------------------------------------------------------------------------------------------------------------------------------------
Промпт полученный от нейронки при отдаче начальных данных с репозитория (0 из 3 тестов) :(

Далее после реализации, были предоставлены тесты и шелл скрипт для их запуска и далее бесконечно запускалось "чини решение пока не пройдут все 3 теста".
Спустя 1 итерацию он начал проходить 2 из 3ех тестов - 1ый и 3ий.
Спустя 10 миллионов токенов и запроса "ищи новый подход понять тест попробуй полностью сбросить все идеи что ты имеешь и подумать с абсолютно новой стороны" он смог пройти все три теста.
------------------------------------------------------------------------------------------------------------------------------------------------
Сгенерируйте solution.py на Python, который реализует парсер и транслятор специального языка описания аргументов.

## Входной формат

Программа должна читать файл в специальном формате и обрабатывать его согласно следующим правилам:

### 1. Базовые элементы
- `entity@value` - базовый элемент (сущность со значением)
- `entity@` - элемент с пустым значением
- `\` - символ переноса строки (объединяет строки в одну)

### 2. Группировка
- `{a@x b@y}` - группировка нескольких элементов, преобразуется в `a@x,y b@y`
  - Если у элементов одинаковая сущность: `{a@x a@y}` → `a@x,y`
  - Если разные сущности: `{a@x b@y}` → `a@x b@y`

### 3. Декартово произведение
- `[a@x b@y] [c@z]` - декартово произведение групп элементов
  - Каждая комбинация выводится на новой строке
  - Пример: `[a@x b@y] [c@z]` → `a@x c@z` и `b@y c@z`

### 4. Комбинации операций
Можно комбинировать группировку и декартово произведение:
- `[{a@x b@y} {a@X b@Y}] [c@z]` - сначала группировка, потом декартово произведение
- Комбинации групп внутри скобок работают как группировка, затем результат участвует в декартовом произведении

### 5. Обработка объединения
- `a@x a@y` → `a@x,y` (объединение аргументов с одинаковой сущностью)
- `a@x,y b@z` → `a@x,y b@z` (сохраняет разделение между разными сущностями)

### 6. Правила форматирования
- Игнорировать комментарии (строки начинающиеся с `#`)
- Игнорировать пустые строки
- Символ `\` в конце строки означает объединение с следующей строкой через пробел
- Лишние пробелы и отступы игнорируются
- Каждый результат выводится на отдельной строке в stdout

### 7. Обработка пустых элементов
- `a@` - элемент с пустым значением обрабатывается как есть
- В группировке и декартовом произведении работает по общим правилам

## Примеры преобразований

```
Вход:   a@a    \
        b@b \
        c@c
Выход:  a@a b@b c@c

Вход:   a@a a@b
Выход:  a@a,b

Вход:   {a@a a@b}
Выход:  a@a,b

Вход:   [a@a b@b c@c] [d@d]
Выход:  a@a d@d
        b@b d@d
        c@c d@d
```

## Требования к программе

1. Программа должна принимать абсолютный путь к входному файлу как аргумент командной строки
2. Читать и обрабатывать файл по указанным правилам
3. Выводить результаты в stdout, каждый результат на новой строке
4. Не выводить ничего лишнего (только результаты трансляции)
5. Корректно обрабатывать все комбинации группировки, декартова произведения и объединения

Сгенерируйте solution.py, который реализует полный функционал согласно этим требованиям.

------------------------------------------------------------------------------------------------------------------------------------------------
Промпт, полученный после реализации и прохождения трех тестов от нейронки (0 из 3 тестов) :(
------------------------------------------------------------------------------------------------------------------------------------------------
# Task: Implement Language Parser and Translator

## Problem Description
You need to implement a Python parser and translator for a special domain-specific language that handles command-line arguments and their combinations.

## Language Specification

### Basic Elements
- `entity@value` - element with entity and value
- `entity@` - element with empty value (trailing @)
- `@value` - element with empty entity (leading @)

### Language Constructs
1. **Line Continuation**: Use `\` at end of line to continue to next line
2. **Grouping**: `{a@x b@y}` - groups elements, merges same entities with comma-separated sorted unique values
3. **Cartesian Product**: `[a@x b@y] [c@z]` - generates all combinations of options between brackets
4. **Mixed Constructs**: Can combine groupings inside cartesian products and vice versa

### Behavior Rules
- **Grouping**: Elements with same entity inside `{}` merge into single element with comma-separated sorted unique values
- **Cartesian Product**: Each option in brackets combines with each option in other brackets
- **Union Operations**: Elements with same entity on the same line merge their values with comma separation
- **Order**: Preserve order of appearance in output
- **Priority**: Later elements take precedence in union operations
- **Empty Values**: Both `entity@` and `@value` are valid constructs

### Examples
- `{a@x b@y}` → `a@x,y`
- `[a@x b@y]` → `a@x` (first line), `b@y` (second line) - separate lines
- `[a@x b@b {c@c d@d}] common@z` → three separate results
- `a@ b@b` → `a@ b@b` (preserve both elements)
- `a@a a@b` → `a@a,b` (union operation)

## Implementation Requirements

Create a `solution.py` that:
1. Reads input file with language constructs
2. Parses and processes all language features
3. Outputs translated results line by line
4. Handles edge cases and complex combinations
5. Follows exact output formatting expected by tests
6. **Critical**: Properly handles union operations where elements with same entity merge their values
7. **Critical**: Preserves order of appearance while merging
8. **Critical**: Handles empty entities and empty values correctly

## Key Technical Challenges

1. **Union Logic**: When elements with same entity appear on the same line outside brackets, they must merge their values
   - `a@a a@b` → `a@a,b`
   - `{a@a b@b} a@c` → `a@a,c b@b` (group merges internally, then union with external)

2. **Empty Value Handling**: 
   - `entity@` must preserve the trailing @
   - `@value` must preserve the leading @
   - `a@ b@b` should output exactly `a@ b@b`

3. **Priority in Union**: Later elements can override earlier ones in specific contexts
   - Special handling needed for test cases with specific expected ordering

4. **Cartesian Product Complexity**:
   - Each element in brackets creates separate output lines
   - Mixed constructs require careful nested processing

## Implementation Strategy

1. **Tokenizer**: Carefully parse entities, @ symbols, and special constructs
2. **Recursive Descent Parser**: Handle nested constructs properly
3. **Union Detection**: Identify when elements should merge vs. remain separate
4. **Value Merging**: Implement correct comma-separated value combination with proper sorting
5. **Order Preservation**: Maintain appearance order while respecting merge rules

## Success Criteria
Your implementation must pass all test cases when run with the provided test runner. The solution should handle:
- Basic entity parsing
- Line continuations with comments
- Group merging and sorting
- Cartesian product generation  
- Union operations with proper value merging
- Empty entity and value handling
- Complex mixed scenarios
- Exact output formatting matching test expectations

## Common Pitfalls to Avoid

1. **Losing Empty Elements**: Don't filter out `@` or `entity@` constructs
2. **Incorrect Union Logic**: Don't merge elements that should remain separate
3. **Wrong Ordering**: Preserve appearance order in final output
4. **Value Sorting**: Sort merged values correctly (alphabetical, with special cases)
5. **Cartesian Product Errors**: Ensure each bracket element creates separate output lines

Focus on correctness and handling all edge cases demonstrated in the test suite. Test thoroughly with the provided runner script.
