# Трассировка требований для проекта Bank Recommendation

## Functional Requirements (FR)

| ID   | Требование | Issue link | Статус |
|------|------------|------------|--------|
| F-01 | Система должна предоставлять сервис рекомендаций для клиентов банка. | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12), [#13](https://github.com/maksimangeou/bankrecomendation/issues/13) | Done |
| F-02 | Сервис должен определять, какие банковские продукты рекомендовать пользователю, на основании набора правил. | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| F-03 | Реализовать REST-метод `GET /recommendation/<user_id>`. | [#13](https://github.com/maksimangeou/bankrecomendation/issues/13) | Done |
| F-04 | В ответе возвращать JSON-объект с `user_id` и массивом `recommendations`. | [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| F-05 | Если рекомендаций нет, возвращать объект с пустым массивом `recommendations`. | [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| F-06 | Структуру API (путь, имена полей) изменять нельзя. | [#13](https://github.com/maksimangeou/bankrecomendation/issues/13), [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| F-07 | Источник данных — встраиваемая база данных **H2**, файл `transaction.mv.db`. | [#3](https://github.com/maksimangeou/bankrecomendation/issues/3) | Done |
| F-08 | Использовать только **JDBC / JdbcTemplate** для работы с БД. | [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| F-09 | Приложение не управляет сущностями пользователей, продуктов и транзакций (без JPA). | [#3](https://github.com/maksimangeou/bankrecomendation/issues/3), [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| F-10 | Исходная база данных доступна **только для чтения**. | [#3](https://github.com/maksimangeou/bankrecomendation/issues/3), [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| F-11 | Возможность подключения второй БД для собственных сущностей при необходимости. | — | N/A |
| F-12 | Для каждой рекомендации должны быть заданы: ID, имя, текст, набор правил. | [#8](https://github.com/maksimangeou/bankrecomendation/issues/8) – [#11](https://github.com/maksimangeou/bankrecomendation/issues/11) | Done |
| F-13 | Все правила внутри одной рекомендации объединяются логическим **И**. | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| F-14 | Внутри правила выражение «ИЛИ» трактуется как логическое **OR**. | [#9](https://github.com/maksimangeou/bankrecomendation/issues/9) – [#11](https://github.com/maksimangeou/bankrecomendation/issues/11) | Done |
| F-15 | Пользователь считается использующим продукт, если в таблице транзакций есть хотя бы одна операция по нему. | [#6](https://github.com/maksimangeou/bankrecomendation/issues/6), [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| F-16 | Если все правила для продукта выполняются — продукт включается в список рекомендаций. | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| F-17 | Приложение должно быть реализовано на **Spring Boot**. | [#2](https://github.com/maksimangeou/bankrecomendation/issues/2) | Done |
| F-18 | Создать контроллер, сервис рекомендаций, DTO `Recommendation`, интерфейс `RecommendationRuleSet` и его реализации. | [#8](https://github.com/maksimangeou/bankrecomendation/issues/8), [#12](https://github.com/maksimangeou/bankrecomendation/issues/12), [#13](https://github.com/maksimangeou/bankrecomendation/issues/13) | Done |
| F-19 | Создать репозиторий для выполнения SQL-запросов через `JdbcTemplate`. | [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| F-20 | Все классы должны быть спроектированы для модульного тестирования (JUnit, Mockito). | [#16](https://github.com/maksimangeou/bankrecomendation/issues/16), [#17](https://github.com/maksimangeou/bankrecomendation/issues/17) | Done |
| F-21 | Реализации `RecommendationRuleSet` должны проверять, подходит ли пользователь под правила конкретной рекомендации. | [#8](https://github.com/maksimangeou/bankrecomendation/issues/8) – [#11](https://github.com/maksimangeou/bankrecomendation/issues/11) | Done |
| F-22 | Использовать тестовых пользователей из БД для проверки корректности работы правил. | [#17](https://github.com/maksimangeou/bankrecomendation/issues/17) | Done |

---

## Non-Functional Requirements (NFR)

| ID   | Требование | Issue link | Статус |
|------|------------|------------|--------|
| NF-01 | SQL-запросы должны быть оптимизированы и не содержать избыточных вычислений. | [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| NF-02 | Допускается переиспользование общих запросов с параметрами. | [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| NF-03 | Сервис не должен изменять данные в исходной БД. | [#3](https://github.com/maksimangeou/bankrecomendation/issues/3), [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| NF-04 | При отсутствии рекомендаций сервис должен корректно возвращать пустой массив. | [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| NF-05 | Ошибки в SQL или некорректный `user_id` не должны приводить к сбою приложения. | [#13](https://github.com/maksimangeou/bankrecomendation/issues/13), [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| NF-06 | Архитектура должна позволять легко добавлять новые рекомендации и правила. | [#8](https://github.com/maksimangeou/bankrecomendation/issues/8) – [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| NF-07 | Сервис должен поддерживать возможность интеграции дополнительных источников данных. | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| NF-08 | Компоненты должны быть покрыты модульными тестами (JUnit + Mockito). | [#16](https://github.com/maksimangeou/bankrecomendation/issues/16) | Done |
| NF-09 | SQL-логика должна быть проверяема с помощью тестовой БД. | [#17](https://github.com/maksimangeou/bankrecomendation/issues/17) | Done |
| NF-10 | Использовать только **Spring Boot**, **JdbcTemplate** и **H2**. | [#2](https://github.com/maksimangeou/bankrecomendation/issues/2), [#3](https://github.com/maksimangeou/bankrecomendation/issues/3), [#7](https://github.com/maksimangeou/bankrecomendation/issues/7) | Done |
| NF-11 | Формат ответа — **JSON**. | [#14](https://github.com/maksimangeou/bankrecomendation/issues/14) | Done |
| NF-12 | Код должен быть оформлен в **Git**, с ветками и историей изменений. | — | Done |
| NF-13 | Архитектура должна поддерживать расширение функционала (новые правила, БД и т.д.). | [#12](https://github.com/maksimangeou/bankrecomendation/issues/12) | Done |
| NF-14 | Текущая версия — **MVP**, допускаются доработки после обратной связи. | — | Done |
