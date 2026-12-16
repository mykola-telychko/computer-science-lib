# Каталог вправ

Цей каталог класифікує задачі в папці `exercises/` за темою навчання.
Спочатку вивчаються базові JavaScript-функції та масиви, потім асинхронність,
закриття стану, об'єкти і складніші структури даних. Після цього можна переходити
до динамічного програмування та задач backtracking.

Позначення складності:

- `B` — базова задача
- `M` — середня
- `H` — складна
- `L` — LeetCode Easy/Medium/Hard за назвою задачі, де це визначено

Статус не означає перевірку рішень тестами: він показує лише відсутність або
наявність текстового описання задачі в папці.

## Поточна структура рівнів

```text
exercises/
|-- primitive/       базові задачі та навчальні тексти
|-- intermediate/   типові JavaScript-задачі середнього рівня
|-- DynamicProg/    задачі динамічного програмування
|-- advanced/       список задач просунутого рівня
|-- PLAN.txt
`-- LIST.md
```

У таблицях JavaScript-фундаменту, масивів, асинхронності та стану назви папок
відносяться до [intermediate/](/Users/avanti/Documents/projects/GitHub/computer-science-lib/exercises/intermediate).
Наприклад, `counter` означає `intermediate/counter`.

## Початковий рівень

Папка [primitive/](/Users/avanti/Documents/projects/GitHub/computer-science-lib/exercises/primitive)
містить базові навчальні матеріали з циклів, масивів і функціональних операцій.

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Базовий JavaScript | [javascript/](primitive/javascript/) | функції, масиви, модульна логіка | B |
| Масиви: `map` | [map/](primitive/javascript/map/) | перетворення кожного елемента | B |
| Масиви: `reduce` | [reduce/](primitive/javascript/reduce/) | accumulator, агрегація | B |
| Масиви: `map` + `reduce` | [map-reduce/](primitive/javascript/map-reduce/) | поєднання перетворення й агрегації | B-M |

Ця секція все ще вимагає окремих задач у форматі `task.txt` + `solution.js`
та автоматичних перевірок. На поточному етапі більшість матеріалу є текстовими
завданнями або демонстраційними JS-файлами.

## Просунутий рівень

[advanced/](/Users/avanti/Documents/projects/GitHub/computer-science-lib/exercises/advanced)
містить поки що лише посилання на платформу Ukrainian Olympiad in Informatics.
Цю папку не слід вважати повноцінним розділом до того, як задачі отримають
локальні тексти, теми, складність і посилання на рішення.

## Рекомендований порядок навчання

1. Базові масиви і callbacks у `primitive/`.
2. Функції, замикання та лексичний контекст у `intermediate/`:
   `counter`, `counter2`, `argLen`, `oneFnCall`, `tobeornottobe`.
3. Масиви та callback-функції у `intermediate/`:
   `applyTransformFn`, `filterEl`, `arrReduce`, `chunkArray`, `sortBy`,
   `flattenDeeplyNested`, `сompactObject`.
4. Об'єкти та композиція даних у `intermediate/`:
   `isObjectEmpty`, `groupBy`, `joinArraysByID`, `arrayWrapper`,
   `fnComposition`, `chain-compare`.
5. Асинхронність і час у `intermediate/`:
   `sleep`, `twoPromise`, `promiseTimeLimit`, `asyncFnsInParallel`,
   `timeoutCancellation`, `intervalCancellation`, `debounce`, `cacheTimeLimit`.
6. Інкапсуляція стану та патерни кешування у `intermediate/`:
   `calculatorMethodChaining`, `mamoize`, `eventEmitter`, `cacheTimeLimit`.
7. Динамічне програмування і задачі на масиви і рядки в `DynamicProg/`:
   зв'язки `DynamicProg/` із рекурсією та динамічним програмуванням.

## JavaScript-фундамент

| Ключова тема | Папки задач | Підтеми | Складність | Опис / умова |
|---|---|---|---|---|
| Функції та аргументи | [argLen/](intermediate/argLen/) | rest-параметри, кількість аргументів | B | Є |
| Прототипи JavaScript | [arrPrototypeLast/](intermediate/arrPrototypeLast/) | `Array.prototype`, порожній масив | B | Є |
| Класи і протоколи об'єктів | [arrayWrapper/](intermediate/arrayWrapper/) | constructor, coercion, operator addition | M | Є |
| Fluent API і методи класу | [calculatorMethodChaining/](intermediate/calculatorMethodChaining/) | chaining, division by zero | M | Є |
| Замикання | [counter/](intermediate/counter/) · [counter2/](intermediate/counter2/) · [oneFnCall/](intermediate/oneFnCall/) | mutable state, guard, increment/reset | B | Є |
| Асерції і порівняння | [tobeornottobe/](intermediate/tobeornottobe/) · [chain-compare/](intermediate/chain-compare/) | strict equality, deep equality, `not` | B | Є часткове / повне пояснення |
| Memoization і кешування | [mamoize/](intermediate/mamoize/) | cache by arguments, повторні виклики | M | Є |

## Масиви та обробка даних

| Ключова тема | Папки задач | Підтеми | Складність | Опис / умова |
|---|---|---|---|---|
| Розбиття масиву | [chunkArray/](intermediate/chunkArray/) | chunk size, subarrays | B | Є |
| Глибоке розгортання масиву | [flattenDeeplyNested/](intermediate/flattenDeeplyNested/) | recursion, depth limit | M | Є |
| Очищення вкладених даних | [сompactObject/](intermediate/сompactObject/) | falsy values, deep traversal | M | Є |
| Групування даних | [groupBy/](intermediate/groupBy/) | grouping, computed keys | M | Є |
| Об'єднання даних за ключем | [joinArraysByID/](intermediate/joinArraysByID/) | hash map, merge, sort, unique ID | M | Є |
| Сортування за callback | [sortBy/](intermediate/sortBy/) | key function, ascending order | M | Є |
| Перевірка порожнього об'єкта | [isObjectEmpty/](intermediate/isObjectEmpty/) | key enumeration, arrays/objects | B | Є |

## Функції вищого порядку і патерни

| Ключова тема | Папки задач | Підтеми | Складність | Опис / умова |
|---|---|---|---|---|
| `map` | [applyTransformFn/](intermediate/applyTransformFn/) | callback, index, arrays | B | Текст відсутній |
| `reduce` | [arrReduce/](intermediate/arrReduce/) | accumulator, init, arrays | B | Текст відсутній |
| `filter` | [filterEl/](intermediate/filterEl/) | predicate, custom callback | B | Текст відсутній |
| Композиція функцій | [fnComposition/](intermediate/fnComposition/) | reduceRight, identity, pipeline | B-M | Текст відсутній |
| Групування функціональних даних | [groupBy/](intermediate/groupBy/) | grouping by computed key | M | Є |
| Сортування через callback | [sortBy/](intermediate/sortBy/) | key extraction, ascending order | M | Є |

## Асинхронність і таймери

| Ключова тема | Папки задач | Підтеми | Складність | Опис / умова |
|---|---|---|---|---|
| Promise basics | [sleep/](intermediate/sleep/) · [twoPromise/](intermediate/twoPromise/) | setTimeout, resolved values | B | Є |
| Таймаут Promise | [promiseTimeLimit/](intermediate/promiseTimeLimit/) | race, time limit, rejection | M | Є |
| Паралельні асинхронні задачі | [asyncFnsInParallel/](intermediate/asyncFnsInParallel/) | parallelism, Promise.all без built-in | M | Є |
| Скасування timeout | [timeoutCancellation/](intermediate/timeoutCancellation/) | setTimeout, cancel function | M | Є |
| Скасування interval | [intervalCancellation/](intermediate/intervalCancellation/) | setInterval, cleanup | M | Є |
| Debounce | [debounce/](intermediate/debounce/) | timer reset, latest arguments | M | Є |
| Cache з TTL | [cacheTimeLimit/](intermediate/cacheTimeLimit/) | Map, expiration, key overwrite | M | Є |

## Події і стан

| Ключова тема | Папки задач | Підтеми | Складність | Опис / умова |
|---|---|---|---|---|
| Observer / Pub-Sub | [eventEmitter/](intermediate/eventEmitter/) | subscribe, emit, unsubscribe | M | Є |
| Cache і TTL | [cacheTimeLimit/](intermediate/cacheTimeLimit/) | expiration, count of valid entries | M | Є |
| Memoization | [mamoize/](intermediate/mamoize/) | caching by argument list | M | Є |
| Stateful closure | [counter2/](intermediate/counter2/) | reset, increment, decrement | B | Є |

# Динамічне програмування

Папка `DynamicProg/` має метку навчальної теми з LeetCode, але деякі задачі
потрібно вивчати через суміжні техніки. Нижче класифікація ґрунтується на
реальній моделі рішення, а не лише на назві папки.

## Рекомендована послідовність

1. Одновимірний DP: Climbing Stairs, Pascal, Maximum Subarray, Buy/Sell.
2. Сітки: Unique Paths, Unique Paths II, Minimum Path Sum, Triangle.
3. Підпослідовності і рядки:
   Edit Distance, Decode Ways, Distinct Subsequences, Regular/Wildcard Matching.
4. Паліндроми: checkPalindrome, Palindrome Partitioning I/II.
5. Дужки і інтервали:
   Longest Valid Parentheses, Scramble String, Interleaving String.
6. Дерева і бінарні пошукові дерева:
   Binary Tree Maximum Path Sum, Unique Binary Search Trees I/II.
7. Додаткові складні моделі:
   Maximal Rectangle, Trapping Rain Water, Jump Games.

## 1. Лінійні та одновимірні моделі

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| 1D DP: Fibonacci-патерн | [climbingStairs/](DynamicProg/climbingStairs/) | recurrence, state, linear DP | B-M |
| 1D DP: максимальний підмасив | [maximumSubarray/](DynamicProg/maximumSubarray/) | Kadane, running sum, reset | M |
| Комбінаторика і рядки Паскаля | [pascalsTriangle/](DynamicProg/pascalsTriangle/) · [PascalsTriangleII/](DynamicProg/PascalsTriangleII/) | Pascal rows, previous row, O(n) space | B-M |
| Декодування рядків | [DecodeWays/](DynamicProg/DecodeWays/) | previous states, digit validity | M |
| Greedy: досяжність у масиві | [jumpGame/](DynamicProg/jumpGame/) · [jumpGameII/](DynamicProg/jumpGameII/) | farthest reach, minimum jumps | M |
| Купівля/продаж акцій | [BuySellStock/](DynamicProg/BuySellStock/) · [BuySellStockII/](DynamicProg/BuySellStockII/) · [BuySellStockIII/](DynamicProg/BuySellStockIII/) | state, transactions, running minimum | B-M/H |

## 2. Сітки і багатовимірний DP

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Кількість шляхів у сітці | [uniquePaths/](DynamicProg/uniquePaths/) · [uniquePath2/](DynamicProg/uniquePath2/) | down/right transitions, obstacles | M |
| Мінімальний шлях у сітці | [minPathSum/](DynamicProg/minPathSum/) | 2D state, minimum sum | M |
| Шлях у трікутнику | [Triangle/](DynamicProg/Triangle/) | bottom-up, O(n) auxiliary state | M |
| Ланцюжки в матриці | [MaximalRectangle/](DynamicProg/MaximalRectangle/) | histogram, monotonic stack | H |
| Two pointers і накопичена вода | [trappingRainWater/](DynamicProg/trappingRainWater/) | left/right max, prefix/suffix | M-H |

## 3. Рядки і підпослідовності

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Кількість підпослідовностей | [distinctSubsequences/](DynamicProg/distinctSubsequences/) | 2D recurrence, strings | H |
| Редагування рядків | [EditDistance/](DynamicProg/EditDistance/) | insert/delete/replace, Levenshtein | M-H |
| Перемішування рядків | [InterleavingString/](DynamicProg/InterleavingString/) | merge, matching prefixes | M-H |
| Узгодження шаблонів | [wildcardMatching/](DynamicProg/wildcardMatching/) · [regExp/](DynamicProg/regExp/) | `*`, `?`, `.`, backtracking / DP | H |

## 4. Паліндроми і розбиття рядка

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Паліндромний підрядок | [checkPalindrome/](DynamicProg/checkPalindrome/) | expand around center | M |
| Розбиття на паліндроми | [PalindromePartitioning/](DynamicProg/PalindromePartitioning/) · [PalindromePartitioningII/](DynamicProg/PalindromePartitioningII/) | partitions, minimum cuts | M-H |

## 5. Дужки, інтервали і порівняння виразів

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Генерація дужок | [generateParentheses/](DynamicProg/generateParentheses/) | backtracking, recursion, pruning | M |
| Найдовша валідна дужкова послідовність | [longestValidParentheses/](DynamicProg/longestValidParentheses/) | stack, 1D DP | H |
| Перемішані рядки | [ScrambleString/](DynamicProg/ScrambleString/) | interval DP, split point, memoization | H |

## 6. Дерева та бінарні пошукові дерева

| Ключова тема | Папки задач | Підтеми | Складність |
|---|---|---|---|
| Максимальний шлях у дереві | [BinaryTreeMaxPathSum/](DynamicProg/BinaryTreeMaxPathSum/) | tree DP, postorder, global maximum | H |
| Кількість BST | [UniqueBinarySearchTrees/](DynamicProg/UniqueBinarySearchTrees/) | Catalan DP, root split | M |
| Побудова всіх BST | [UniqueBinarySearchTreesII/](DynamicProg/UniqueBinarySearchTreesII/) | backtracking, Catalan structures | M-H |

# Теми для подальшого угруповання

Коли папки будуть перейменовані або розділені на рівні складності, додайте до кожної
задачі загальну метаінформацію:

- джерело: LeetCode / власна задача / інше;
- номер задачі;
- difficulty;
- основна тема;
- вторинні теми;
- очікувана часова складність;
- очікувана просторова складність;
- canonical solution;
- alternative solutions;
- стан покриття тестами;
- остання перевірка.

Приклад каталожного запису:

```text
slug: longest-valid-parentheses
title: Longest Valid Parentheses
topic: dynamic-programming
secondary: stack, strings
difficulty: hard
time: O(n)
space: O(n)
status: implemented
tests: missing
```
