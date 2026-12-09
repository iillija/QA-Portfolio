# Итоговый отчёт о тестировании SauceDemo

## 1. Общая информация

| Параметр | Значение |
|---|---|
| ID документа | TSR-SD-001 |
| Приложение | [SauceDemo](https://www.saucedemo.com/) |
| Дата тестирования | 09.12.2026 |
| Операционная система | Windows 10 |
| Браузер | Google Chrome 158.0.8127.38 |
| Тип тестирования | Ручное функциональное, UI, исследовательское |

### Связанные документы

| Документ | Ссылка |
|---|---|
| Тест-план | [TP-SD-001](../../test_plans/saucedemo/test_plan.md) |
| Требования | [REQ-SD](../../requirements/saucedemo/requirements.md) |
| Тестовые сценарии | [TS-SD](../../test_scenarios/saucedemo/test_scenarios.md) |
| Тест-кейсы: Login | [TC-SD-LG](../../test_cases/saucedemo/login_test_cases.md) |
| Тест-кейсы: Inventory | [TC-SD-INV](../../test_cases/saucedemo/inventory_test_cases.md) |
| Тест-кейсы: Cart | [TC-SD-CART](../../test_cases/saucedemo/cart_test_cases.md) |
| Тест-кейсы: Checkout | [TC-SD-CHK](../../test_cases/saucedemo/checkout_test_cases.md) |
| Чек-лист | [CL-SD](../../check_lists/saucedemo/check_list.md) |
| Выполнение тестов | [TE-SD-001](../../test_execution/saucedemo/test_execution.md) |
| Баг-репорты | [BUG-SD](../../bug_reports/saucedemo/bug_reports.md) |
| Исследовательское тестирование | [ET-SD-001](../../exploratory_testing/saucedemo/exploratory_testing.md) |

## Краткая сводка

| Показатель | Значение |
|---|---:|
| Тест-кейсов | 38 |
| Passed / Failed | 27 / 11 |
| Pass Rate тест-кейсов | 71,1% |
| Проверок чек-листа | 18 |
| Passed / Failed | 13 / 5 |
| Pass Rate чек-листа | 72,2% |
| Исследовательских сессий | 1 |
| Обнаружено дефектов | 16 |
| Требований | 27 |
| Рекомендация | Релиз не рекомендован |

### Объём тестирования

**Проверены модули:**   
- Login
- Inventory 
- Cart
- Checkout

## 2. Результаты тестирования

### Результаты тест-кейсов

| Показатель | Результат |
|---|---:|
| Total | 38 |
| Passed | 27 |
| Failed | 11 |
| Blocked | 0 |
| Not Run | 0 |

### Итоги по модулям

| Модуль | Всего | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Login | 11 | 11 | 0 | 100% |
| Inventory | 5 | 1 | 4 | 20% |
| Cart | 9 | 4 | 5 | 44,4% |
| Checkout | 13 | 11 | 2 | 84,6% |
| **Итого** | **38** | **27** | **11** | **71,1%** |

### Результаты UI-чек-листа

| Показатель | Результат |
|---|---:|
| Total | 18 |
| Passed | 13 |
| Failed | 5 |
| Blocked | 0 |
| Not Run | 0 |

### Итоги по модулям

| Модуль | Total | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Login | 2 | 1 | 1 | 50% |
| Inventory | 8 | 5 | 3 | 62,5% |
| Cart | 3 | 2 | 1 | 66,7% |
| Checkout | 5 | 5 | 0 | 100% |
| **Итого** | **18** | **13** | **5** | **72,2%** |

## 3. Обнаруженные дефекты

В ходе тестирования зарегистрировано 16 дефектов.

### Распределение по серьёзности

| Severity | Количество |
|---|---:|
| Critical | 0 |
| Major | 8 |
| Minor | 8 |
| **Итого** | **16** |

### Распределение по учётным записям

| Учётная запись / условие | Количество дефектов |
|---|---:|
| `visual_user` | 5 |
| `problem_user` | 2 |
| `error_user` | 6 |
| Смена пользователя (`standard_user` - другой пользователь) | 2 |
| Неавторизованный пользователь | 1 |
| **Итого** | **16** |

### Список дефектов

| ID | Заголовок | Severity | Priority | Статус |
|---|---|---|---|---|
| [BUG-SD-001](../../bug_reports/saucedemo/bug_reports.md#bug-sd-001) | Авторизация. Текст сообщения об ошибке выходит за границы контейнера | Minor | Low | Open |
| [BUG-SD-002](../../bug_reports/saucedemo/bug_reports.md#bug-sd-002) | Каталог. Отображается изображение собаки у товара Sauce Labs Backpack (visual_user) | Minor | Medium | Open |
| [BUG-SD-003](../../bug_reports/saucedemo/bug_reports.md#bug-sd-003) | Каталог. Иконка корзины смещена относительно верхней панели (visual_user) | Minor | Medium | Open |
| [BUG-SD-004](../../bug_reports/saucedemo/bug_reports.md#bug-sd-004) | Каталог. Иконка бокового меню отображается искажённой (visual_user) | Minor | Low | Open |
| [BUG-SD-005](../../bug_reports/saucedemo/bug_reports.md#bug-sd-005) | Каталог. Кнопка Add to cart выходит за границы контейнера товара Test.allTheThings (visual_user) | Minor | Low | Open |
| [BUG-SD-006](../../bug_reports/saucedemo/bug_reports.md#bug-sd-006) | Корзина. Кнопка Checkout смещена в верхнюю панель (visual_user) | Minor | Medium | Open |
| [BUG-SD-007](../../bug_reports/saucedemo/bug_reports.md#bug-sd-007) | Каталог. Отображается изображение собаки у всех товаров (problem_user) | Minor | High | Open |
| [BUG-SD-008](../../bug_reports/saucedemo/bug_reports.md#bug-sd-008) | Каталог. Смена типа сортировки не меняет порядок отображения товаров (error_user) | Major | Medium | Open |
| [BUG-SD-009](../../bug_reports/saucedemo/bug_reports.md#bug-sd-009) | Страница товара. Отображается некорректная информация о товаре Sauce Labs Fleece Jacket (problem_user) | Minor | Medium | Open |
| [BUG-SD-010](../../bug_reports/saucedemo/bug_reports.md#bug-sd-010) | Каталог и страница товара. Не удаётся добавить в корзину отдельные товары (error_user) | Major | Medium | Open |
| [BUG-SD-011](../../bug_reports/saucedemo/bug_reports.md#bug-sd-011) | Каталог и страница товара. Не удаётся удалить из корзины отдельные товары кнопкой Remove (error_user) | Major | Medium | Open |
| [BUG-SD-012](../../bug_reports/saucedemo/bug_reports.md#bug-sd-012) | Корзина. Содержимое корзины сохраняется при смене пользователя | Major | High | Open |
| [BUG-SD-013](../../bug_reports/saucedemo/bug_reports.md#bug-sd-013) | Оформление заказа. Невозможно ввести данные в поле Last Name (error_user) | Major | Medium | Open |
| [BUG-SD-014](../../bug_reports/saucedemo/bug_reports.md#bug-sd-014) | Оформление заказа. Форма пропускает оформление заказа без заполнения Last Name (error_user) | Major | Medium | Open |
| [BUG-SD-015](../../bug_reports/saucedemo/bug_reports.md#bug-sd-015) | Оформление заказа. Не удаётся завершить заказ нажатием Finish (error_user) | Major | Medium | Open |
| [BUG-SD-016](../../bug_reports/saucedemo/bug_reports.md#bug-sd-016) | Авторизация. Переключение пользователя через изменение Cookie `session-username` позволяет перейти в другой аккаунт | Major | High | Open |

## 4. Покрытие требований

В проекте сформулировано 27 требований. Их покрытие распределяется следующим образом:

| Модуль | Требований | Покрытие |
|---|---:|---|
| Login | 8 | 7 тест-кейсами, 1 исследовательским тестированием |
| Inventory | 5 | 5 тест-кейсами |
| Cart | 6 | 6 тест-кейсами |
| Checkout | 8 | 8 тест-кейсами |
| **Итого** | **27** | **26 тест-кейсами, 1 исследовательским тестированием** |

## 5. Заключение

По результатам тестирования выявлено 16 дефектов, из которых 8 имеют серьёзность Major.

Наиболее проблемными оказались модули Inventory и Cart: в них не прошли 4 из 5 и 5 из 9 тест-кейсов соответственно. В Checkout обнаружены дефекты, влияющие на валидацию данных и завершение заказа.

**Релиз не рекомендован** до анализа и устранения дефектов Major, связанных с сортировкой товаров, работой корзины, изоляцией пользовательских данных и оформлением заказа. После исправления дефектов рекомендуется повторно выполнить неуспешные тест-кейсы и регрессионные проверки затронутых модулей.