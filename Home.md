## Курсовой проект по дисциплине "Проектирование информационных систем"

## Габдуллин Руслан Ринатович, ИДБ-18-06

### 1. Определение требований к модели 

**Тема ВКР:** Разработка средств информационной поддержки предприятия по реализации электронной техники

**Объект исследований:** Процессы предприятия по реализации электронной техники

**Предмет исследований:** Средства информационной поддержки предприятия по реализации электронной техники

**Процессы верхнего уровня:** 
* А1 Управлять продажами
* А2 Подготовка товаров
* А3 Заключение договора купли-продажи
* А4 Выдача электронной техники
* А5 Получение обратной связи

**Точка зрения:** Владелец предприятия по реализации электронной техники

**Цель моделирования:** Повышение качества процессов информационной поддержки

### 2. Функциональное моделирование процессов 

* A-0 (контекстная диаграмма)

![none](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/01_A0.png)

* A0 (диаграмма верхнего уровня)

![A0](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/02_A0.png)

* A1 (декомпозиция блока "Управление продажами")

![A1](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/03_A1.png)

* A2 (декомпозиция блока "Подготовка электронной техники")

![A2](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/06_A2.png)

* A3 (декомпозиция блока "Заключение договора")

![A3](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/08_A3.png)

* A4 (декомпозиция блока "Выдача электронной техники")

![A4](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/09_A4.png)

* A5 (декомпозиция блока "Получение обратной связи")

![A5](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/11_A5.png)

### 3. Функциональное моделирование программных и информационных средств (DFD) [✋](https://github.com/stankin/design-part-2/wiki/LR-2)

**Конфигурация технических средств:** ПК, сервер.

**Конфигурация программных средств:** многоуровневые

**Допустимые виды хранилищ и их размещение:** базы данных

* A12 Автоматизация процесса А12

![13](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/04_A12.png)

* A13 Автоматизация процесса А13

![A13](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/05_A13.png)

* A22 Автоматизация процесса А22

![A22](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/07_A22.png)

* A13 Автоматизация процесса А42

![A42](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/10_A42.png)

* A53 Автоматизация процесса А52

![A53](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/12_A53.png)

### 4. Описание выбранного процесса [✋](https://github.com/stankin/design-part-2/wiki/LR-3) в формате прецедента (Use Case) [✋](https://github.com/stankin/design-part-2/wiki/LR-4)

[Диаграмма UML Use Case](https://github.com/LLlepek/Ruslan.github.io/blob/main/Курсовая%20работа/UML_1.txt)

![p4](https://www.plantuml.com/plantuml/png/JCp12GD124RXkrLOIdf81UAQ6LaT5-VVGxeFWHnoU_3WUsn8uyuWsgUlIrgIirRfx4fZz6qq_J1MRurVfs7MiIdi1KPn-vZWmziKNkkFkaHF6VR4Euo_MzO88n95zQUHAjX960YYz_sAIKzog8ajt0pnJmXHhbw89sC2zg099Fe1Hls4Wbse1PPVcFaZNsT3Ao50GzYTVVlUlCnZ0mNynOvNCkKbzZcdyiosFFTapBcCzRYMIL3nloNXGhcECyvt_9hmKLv8eaquvGs-AyxHFmseTfKHQ3zOKrxZiv49__PGL5gGpObU58PTQj36c6fcJy_HmV62BMzGMteqvc4ukEqF1rGkLzGVLgaayb9EA5FI912EpmJ2GXBYBJjIxnaxe1O8ZfOptNDv0uWrs7E8lCCdp_v92qoanL8c6kryNzJnelSwWfFq-AZ7LXFB02xs9Ur31ym_nenMNW4wFpW1GZCP8TvC8ooyFJLyINGTXdJi5PcZDmIL1d6UqZPqeJzbYowxlenQXrYymw8Qw-omkCRQm5HQzZ_n8ZqhQiIApx6UZBaPtD_XR-4F)

**4.1 Идентификатор прецедента:** А12

**4.2 Название прецедента:** Анализ качества работы предприятия

**4.3 Контекст:** А1

**4.4 Участники (actors) и цели (goals):**

| Участник  | Категория  | Цель (goal) |
|---|---|---|
| Руководитель | Основной  | Проанализировать эффективность предприятия |
| Приложение | Инструмент  | Предоставление средств для анализа эффективности |

**4.5 Предусловия (pre-conditions):**

* Информация о работе предприятия

* Руководитель

* Приложение

**4.6 Постусловия (post-conditions):**

* Выполненный анализ эффективности предприятия

**4.7 Основной поток выполнения (main flow)**:

| Участник  | Действие (activity)  | Ожидаемый результат |
|---|---|---|
| Приложение | Сбор статистики о работе предприятия | Хранение данных о работе предприятия |
| Приложение | Обработка данных о продажах | Форма с эффективностью сотрудников |
| Руководитель | Анализ успешности сотрудников | Проанализированы данные об эффективности сотрудников |
| Приложение | Обработка отзывов | Форма с отзывами |
| Руководитель | Анализ отзывов | Проанализированные отзывы |

**4.8 Исключения (exceptions):**

| Условие (риск) | Последствия | Реакция |
|---|---|---|
| Ложные отзывы, созданные сотрудниками | Неверное понимание текущий ситуации по работе предприятия | Создание четких регламентов для сотрудников |
| Отсутствие отзывов | Невозможность провести анализ | Просить потребителей оставлять отзывы |

**4.9 Альтернативы (alternates):**

| Участник  | Действие (activity)  | Ожидаемый результат |
|---|---|---|
| Руководитель | Поставить камеру с записью звука | Сотрудник будет знать что его могут проверить |
| Руководитель | Предложить сувенир, за отзыв | Клиент будет замотивирован оставить отзыв |

* **Триггер (событие, стартующее прецедент):** необходимость проанализировать работу предприятия

* **Номинальная частота повторения прецедента:** 1 раз в неделю

* **Продолжительность прецедента:** 1 час

### 5. Описание структуры объекта [✋](https://github.com/stankin/design-part-2/wiki/LR-3) в формате ERD (Class) [✋](https://github.com/stankin/design-part-2/wiki/LR-5)

* **Описываемый объект:** модуль анализа

* **Диаграмма UML Class:**

![p5](https://www.plantuml.com/plantuml/png/NL71Jkf055qpNp4_m0-ynGkYCM4Z9YnSag4peHFQ3hcTec184ADh5owC2rR6kAn4ZOBo3NV-oDiss4AxQC-vPyuvjst4Le1Dme350nqD1OYGUu68Otx9QatX3VfWaaWUci00F_ErLQns063E2wOPa8I41gI2AZLblfQAUngyG1NleRA-aJ5ZXVyf64aXdFEMxERW7zUHpGXySNCtmqztWolSu5jbyeGFk20y4k3v0dBk6T_n1rDUohJiTeo5aZWILX6Iz63JROEsdUZHNmLZ9vMSUqpT7DFjcOowmoLH6pVRYr-usxp0YkIbmICL_wQR9fbHjWv-xP_4LtU5QtUD7pHTOehhmg7icAzHLDpVwRZLtlNhQR2-5EDAQNKnLA1LvAbTQKS40iQbrqaIzXHvaqU_oAShZwlN_nSVgeJPps8D5Saa37u1)

### 6. Описание алгоритма [✋](https://github.com/stankin/design-part-2/wiki/LR-3) в формате UML (Sequence) [✋](https://github.com/stankin/design-part-2/wiki/LR-6)

* **Описываемые процессы и потоки данных:** A12

* **Диаграмма UML Sequence:**
![p6](http://www.plantuml.com/plantuml/png/pLHBRjH04DttALgpvm8iKAxI_aXOn7Pazx1EJ48M3aAmGKBYmm6GEgEOc37sNA7gHhmgoJ8JHOA4pIoicNBt-rIzaezgxog_pezD_I8hJbpbSfkNHHa_hyeyjRvQfyQus9ULNT5NVaLRccY3vuPwRgYZWQzMrjLsNQUL0TvdSNRY2e_h7scW7bT6RYpj-1J50EGFUGNqMyN5nvb9d7UHgrDWtb6WMmeM_856G5k-q7j9f3wobywdAhPKGc7abNtoJ8gdbZvHW4xWHWnOc1uXlCDl3utlVCxdCB7LuusSyHatV6Nv37yRFaMVD-AHjDkL0IcuLHRadu7Rub8xqqyg42nO9xJvYzl7gDpjuJstT2s4LiZv4YqD444B2XZvjLGxwcIocaXuo1I-g6sTjhY2F4209X6G7oXeOh2y5uNqUctvpVszYJKDRr9m1oGM18-YwUUUsoK_H9j4iscJf7yUt1dzjtd4r8ixI8U5N8Pw2O7choxlJ-3Vp7TYteAkKn-womzQFrcVMp1kk7t4PkqJ7EpIB2PbieUq5gXdPu4l_YVpexH8yENy3G00)

### 7. Описание состава [✋](https://github.com/stankin/design-part-2/wiki/LR-3) в формате UML (Component) [✋](https://github.com/stankin/design-part-2/wiki/LR-7)

* **Описываемый объект:** <комплект поставки>

* **Диаграмма UML Component:**

![p7](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuIhEpimhI2nAp5L8piyjoCzBpIjHgEPoIapEJY_AByrBSSxFoIzI2C_8B4dbSYmgoY-723Zb05LmEUKNfQGM8OlKSY6Pc9bNabgKbfYSIfc928T5NrXuOUl5XWkRG6IiGcAnWeiJYlIi2xilxBYmzSBUYqrWwO0W5EdvGBqxW4hsNTW6KWHI2bOMd5fKbbh4nQMXgQ0K7EYZ11BpCGHp7GCy8LmZBgw080LT4CF724X3zK0e81-etiSGI0DTv92Qbm8CMm00)

### 8. Демонстрация реализации (личная страница)

[Страница](https://github.com/LLlepek/Ruslan.github.io/wiki)

### 9. Подготовка к интерпретации построенных моделей

#### 9.1 Процессная модель "как было" для сравнения [✋](https://github.com/stankin/design-part-2/wiki/sem2): повышение эффективности работы предприятия по реализации электронной техники путем автоматизации рутинных процессов

Решение задачи при помощи методологии PDCA:

1. Этап Plan(Планирование):
#### Проблемы:

* Ведение учета продукции затрачивает много времени;
* Сложности с проведением анализа эффективности на основе рукописных записей;
* Много повторяющихся однотипных действий.

#### Цель: 
* Уменьшение времени на выполнение однотипных действий;
* Повышение качества обслуживания.

#### Требования:
*  Повысить выручку путем снижения времени на выполнение однотипных процессов без увеличения трудозатрат.

#### Ожидаемый результат:
* Повышение выручки без увеличения трудозатрат.
* Более высокое качества обслуживания.

#### Ресурсы, необходимые для достижения ожидаемого результата: 
* Один сервер;
* БД;
* ПК;
* Сеть Интернет.

#### Процессы (запланированные действия):
* Исследование;
* Разработка функциональных моделей и требований к программному средству;
* Поработать удобный UI/UX для приложения;
* Спроектировать базу данных для программного средства;
* Разработка API;
* Тестирование и отладка.

2. Этап Do(Выполнение):
* Разработчик и Заказчик выполняют поставленные выше задачи.

3. Этап Check(Проверка):
* Проверка эффективности ПС в течении трех месяцев. Отслеживание времени затрачиваемого сотрудника, а так же мониторинг отзывов покупателей об обслуживании.

4. Этап Act (Улучшение):
* Если использование ПС выдают ожидаемый результат (повышение выручки и повышение качества обслуживания), то модель внедряется и продолжает эксплуатироваться с последующей доработкой.

#### 9.2 Используемые паттерны выявления проблем в модели "как было" [✋](https://github.com/stankin/design-part-2/wiki/sem3):
* Муда: ручное ведение бумажной отчетности.
* Мура: Отзывы покупателей
* Мури: избыточное количество действий при попытке анализа работы предприятия

#### 9.3 Используемые для решения наиболее существенных проблем паттерны [✋](https://github.com/stankin/design-part-2/wiki/interpret_model) и фреймворки [✋](https://github.com/stankin/design-part-2/wiki/lecture14), связанные с возможностями автоматизации:
Паттерн "Автоматизация уменьшает время выполнения операций". Благодаря внедрению существенно снижается время затрачиваемое на анализа эффективности предприятия не нужно вручную высчитывать количество проданной продукции и обслуженных клиентов

#### 9.4 Возможные антипаттерны в модели "как будет" [✋](https://github.com/stankin/design-part-2/wiki/sem4):

| Категория  | Антипаттерн (риск) | Действие по избежанию |
|---|---|---|
| Разработка | <антипаттерн> | <действие> |
| Архитектура | <антипаттерн> | <действие> |
| Организация | <антипаттерн> | <действие> |
| Среда | <антипаттерн> | <действие> |

### 10. Интерпретация построенных моделей [✋](https://github.com/stankin/design-part-2/wiki/cp-guide)

**10.1 Определение числовых показателей для поставленной цели моделирования:**

**10.2 Определение числовых показателей для цели потенциального проекта автоматизации: [✋](https://github.com/stankin/design-part-2/wiki/interpret_model)**

**10.3 Расчет потенциального эффекта от автоматизации:**

**10.4 Определение числовых показателей и расчет затрат на реализацию проекта автоматизации:**

**10.5 План-факт сравнение для затрат на реализацию: [💻](https://docs.google.com/spreadsheets/d/11KghKnPycU-EtbHJ3dKK5FQjPntsd9ZQ9LVSzg9Ou5E/edit#gid=1983994942)**

**ВЫВОДЫ**

