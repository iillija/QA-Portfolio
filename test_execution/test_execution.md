# Выполнение тестов SauceDemo

## Идентификатор

| Поле | Значение |
|---|---|
| ID | TE-SD-001 |
| Приложение | SauceDemo |
| Браузер | Chrome v158.0.8127.38 |
| ОС | Windows 10 |
| Дата прогона | 09.12.2026 |
| Исполнитель | Ilya (QA Engineer) |

## Статусы

| Статус | Применение |
|---|---|
| Passed | Фактический результат совпал с ожидаемым |
| Failed | Фактический результат не совпал с ожидаемым |
| Blocked | Выполнить предусловия или шаги невозможно |
| Not run | Кейс не выполнялся |

## Результаты выполнения

| Test Case ID | Пользователь | Статус | Bug ID | Comments |
|---|---|---|---|---|
| TC-SD-LG-001 | standard_user | Passed | - | - |
| TC-SD-LG-002 | standard_user | Passed | - | — |
| TC-SD-LG-003 | invalid_user | Passed | — | — |
| TC-SD-LG-004 | locked_out_user | Passed | — | — |
| TC-SD-LG-005 | — | Passed | — | — |
| TC-SD-LG-006 | standard_user | Passed | — | — |
| TC-SD-LG-007 | — | Passed | — | — |
| TC-SD-LG-008 | standard_user | Passed | — | — |
| TC-SD-LG-009 | standard_user | Passed | — | — |
| TC-SD-LG-010 | standard_user | Passed | — | — |
| TC-SD-LG-011 | standard_user | Passed | — | Ожидаемый и фактический результаты совпали, но был обнаружен UI дефект: <br> сообщение об ошибке выходит за границы контейнера (BUG-SD-001) |
| TC-SD-INV-001 | problem_user | Failed | BUG-SD-007 | — |
| TC-SD-INV-002 | error_user | Failed | BUG-SD-008 | — |
| TC-SD-INV-003 | error_user | Failed | BUG-SD-008 | — |
| TC-SD-INV-004 | problem_user | Failed | BUG-SD-009 | — |
| TC-SD-INV-005 | — | Passed | — | — |
| TC-SD-CART-001 | error_user | Failed | BUG-SD-010 | — |
| TC-SD-CART-002 | error_user | Failed | BUG-SD-010 | — |
| TC-SD-CART-003 | error_user | Failed | BUG-SD-011 | — |
| TC-SD-CART-004 | error_user | Failed | BUG-SD-011 | — |
| TC-SD-CART-005 | error_user | Passed | — | — |
| TC-SD-CART-006 | standard_user | Passed | — | — |
| TC-SD-CART-007 | standard_user | Passed | — | — |
| TC-SD-CART-008 | standard_user, error_user | Failed | BUG-SD-012 | — |
| TC-SD-CART-009 | — | Passed | — | — |
| TC-SD-CHK-001 | error_user | Passed | — | — |
| TC-SD-CHK-002 | standard_user | Passed | — | — |
| TC-SD-CHK-003 | error_user | Failed | BUG-SD-013, BUG-SD-014 | — |
| TC-SD-CHK-004 | standard_user | Passed | — | — |
| TC-SD-CHK-005 | error_user | Passed | — | — |
| TC-SD-CHK-006 | standard_user | Passed | — | — |
| TC-SD-CHK-007 | visual_user | Passed | — | — |
| TC-SD-CHK-008 | error_user | Failed | BUG-SD-015 | — |
| TC-SD-CHK-009 | error_user | Passed | — | — |
| TC-SD-CHK-010 | error_user | Passed | — | — |
| TC-SD-CHK-011 | standard_user | Passed | — | — |
| TC-SD-CHK-012 | standard_user | Passed | — | — |
| TC-SD-CHK-013 | standard_user | Passed | — | — |

## Итоги выполнения тест-кейсов

| Показатель | Результат |
|---|---:|
| Total Selected | 38 |
| Passed | 27 |
| Failed | 11 |
| Blocked | 0 |
| Not Run | 0 |

## Итоги по модулям

| Модуль | Total | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Login | 11 | 11 | 0 | 100% |
| Inventory | 5 | 1 | 4 | 20% |
| Cart | 9 | 4 | 5 | 44,4% |
| Checkout | 13 | 11 | 2 | 84,6% |
| **Итого** | **38** | **27** | **11** | **71,1%** |