## Курсовой проект по дисциплине «Проектирование информационных систем» на тему «Проектирование системы учета посещаемости» 
**Тема выпускной квалификационной работы** 

Разработка автоматизированной информационной системы учёта посещаемости

**Объект исследования**: Процесс учёта посещаемости в высших учебных заведениях . 

**Предмет исследования**: Разработка автоматизированной информационной системы учёта посещаемости . 

**Цель моделирования**: Повышение эффективности процессов учёта посещаемости занятий обучающимся на основе автоматизации.. 

**Точка зрения**: Программист 

**Процессы верхнего уровня**: 

**А1** - Составление расписания 

**A2** - Оповещение студентов

**A3** - Учет посещаемости 

**A4** - Ведение журнала посещаемости 

**А5** - Составление отчета 

## Для ознакомления с моделью можно проследовать по ссылке(http://127.0.0.1:2842/fullmodel/index.html?id=3) 
## Контекстная диаграмма 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/01_A0.png) 


## Декомпозиция процесса "Процесс посещения и обучения студента в университете" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/01_A0.png) 


## Декомпозиция процесса "Планирование занятий" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/03_A1.png) 


## Декомпозиция процесса "Оповещение студентов" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/04_A2.png) 


## Декомпозиция процесса "Проведение занятий" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/05_A3.png) 

## Декомпозиция процесса "Контроль посещений" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/08_A4.png)

## Определение основных средств автоматизации 

**Определение конфигурации технических средств** - Сервер . 

**Определение конфигурации программных средств** - Многоуровневые. 

**Определение допустимых видов хранилищ и их размещения** - Таблицы в базе данных. 



## DFD-декомпозиция процесса "Заполнить журнал" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/06_A33.png) 


## DFD-декомпозиция процесса "Внести данные" 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkr/07_A34.png) 




## Завершение идентификации всех потоков 

Построение ERD (диаграммы классов без атрибутов) для всех потоков 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkrUmlPic.jpg) 
[Загрузка модели и диаграммы классов в репозиторий] 
(https://github.com/tosin1307/Tosin1307.github.io/blob/master/vkrUmlPic.jpg)

([Код UML](http://www.plantuml.com/plantuml/uml/bLJFRjDC43ztdyBAlGUxr-_G9afUu3jmoSMrdSQguqLhMpq0KkjIK1L44N10N13Y1L9JKwj9t5UOVIDcjBk9LmfK71nvPtv_PiQpESnoN-J5B67PQPm-zuK_SuB4ppBd1Tlh-y7fYU156WvumeNpR1hd4Tix4eAVgKW_GGW2kGWZqGszOap9X7xkZn9-vlYPquDlqCeIMdY0fcSGSNfC5WhmKLvX-axUo6jeeEvfJC3JNF14ONx0epo71LImHDnx6ycBt9ARsu8TrmbNc2-mbg-XHSaLBEGRQEHDntOIdnJ2psEUAlHNL2Dy0p_b9N8iXcht_rmKGLw8I36-orAUoqjuaALYZ5Eum_BNiARg35D46Iz446qBVul25x34tn9gxFKT4Q0UfoXIomiImz_vnfe7YlkP1eo6AwYHKH92GuvS_Hdq_1fOKZc8NKE3vveKbHy-YvwXUOhs2LgofUe9Y92AB4nP5A6-TBxSbjPt_peyef8ZYbKqad5ANzYi2ZvBV2fjq586reXfuLRrkAsqxprbT4KzT9iRT6RIK7korAqrfYbgcNmicdRw09Kkge7xhGzKZkwfsJ0EpBuPiOOgn0ON--Y3H6ZDCBihijtjeMi-y2Rba2sYRp5qB-VEhiqQUd-a_QBfq03L8i0ZTa9bNrE5tRqUkV-ybpGxGX8ALhWC3cERVuF_NkxlcvjlHyrTjwERUysOPXc92RSZrWraMaodU607Y6r7h1lFZEdJETlLpfcRpHZvgTZ0xHwyxk60MM8gEdHtHZrcn5LWv3AhIXNjxuvw30UYte_Sphl7s3GE8sSMpOuZaQb348iWYKmYd_8mOuTH6XQpv3S0)) 


## Завершение идентификации всех ролей 
Построение ERD (диаграммы классов без атрибутов) для всех ролей

![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/Role.jpg) 
[Загрузка модели и диаграммы классов в репозиторий] 
(https://github.com/tosin1307/Tosin1307.github.io/blob/master/Role.jpg) 
([Код UML](http://www.plantuml.com/plantuml/uml/RL7Dhj9065tVUOhcxkyRkBXSjowCODou6Ti9DCmFcPd643MfacWCHdV6n8Nw1WHj00LyXPatyaodXTQmeVGxvpkdvtotnb9j2y69cUPoHZKLISgfCSaBSdL7q-bOgq9cznLNEdaooIqZLmEjrVCukUEWWAXqndHtz8f4bKUACvDGaroxx-xe_hZjTOCyPDeesM1V_KVtwuoDbE8DyiM_zczywHTkxoftmF_bK-dMqDfWetAxWEDzwp-TbBKQ8uTWEafyyoNeF_6xWiWULAoqvE7SM2O6cSXbRgocLZLRFo8F5dlOBjqEjYjOOjyT8XOKmJZwibLxR92gSGrn_GUtmNDTywfk_A4jCYPjumMj1RJhWASIc9XnQbdymawKOEb-1_dGX5_wT-5p88xrRWyZJQMPAMqVq7dRnMU_y2LegthvhpjYiVBl_ryT57PoeOZGFLRNCJIAs23OMpmHYyHJttjvSzFUjZEA9oKa8YtjVAW-SE4eFKBikJTg2oMaTegpVeLTfDzD5udH2Pda6Ki44yzW4b_INAUSjG1OcI6tJ6Q5uFy0))

## Завершение идентификации всех модулей 
Построение ERD (диаграммы классов без атрибутов) для всех модулей 
![](https://github.com/tosin1307/Tosin1307.github.io/blob/master/module.jpg) 
[Загрузка модели и диаграммы классов в репозиторий] 
(https://github.com/tosin1307/Tosin1307.github.io/blob/master/module.jpg) 

([Код UML](http://www.plantuml.com/plantuml/uml/ZLFDRjD043vtdsBbUm_vQQjA74gH49USkN0njaMi-WUjRN4099kc81G4GkA8EF40QHIhnecTLvXz8sPOsw4R1t6mfU-RRxwTcPszY69Jn8dliUZA3LwQmlIvvPbHn5-peqlJkdeXmYIm7uLUAFZJgHixxEYX4E4hnLnwA45XA6n7_4szPSfb4jg9vqJSZBW1tw66bRo6DHH64t-S15RiXe4I_CHW1QLy3yLEyiGCRCyHIl43RcKA2xY5MhwJ7r1N6gpr6kovo2_F0Zb3RGeRH2dKiCJiIaN8IMQmHPIrR5VOiDUCZaMh7Fyb58Yto6I8FqAk6OpwgyamuOPEXgfDuKIZum8_B8N-vDuvZGywgJJiQKrUYcycarC4PzDUn42x0_c9ZjtDSivbngaX4a29Wi_aebnfUXGiENo5RqRhEUppXAMSmvsQDCAksG8sSYvl_fo1L8rzv9GcqyvlrEjNG8Mzv3ALCypu9JFofa2zlmmKChgUnpr-MXeD-i3yzVcGYig0fLgOhkoJtj7Eo0LrsjhnVotDvBItucrZGOUhmc05v5VHH7VzdXsQ7nIqDPYonlyTBEw_iCdv_zpZDHK0AoGsktN3izid_k3DyN7tdk-nxHDch0qtue5E37LYf1DZnXetHKm66XvgUAJXiOPFD7oguJCDd-EJchgsmtt7V-w8I07B5PRdj85u6jeHkt02E_6ztm00))


## Определение числовых показателей для цели потенциального проекта автоматизации 

Без использования средств автоматизации используются следующие утверждения относительно интенсивности используемых потоков: 

1. Входной поток(пакет) - хранит входные данные для изменения ранее записанных в БД данных и проведения вычислений. 

2. Поток различных событий – события требуемые для определения статусов сообщений, пользователей, ошибках и т.д. 

3. Поток механизмов – количество экземпляров сервисов по обработке по обработке данных из БД. 
Интересуемая метрика – время выполнения задачи в милесекундах. 


Так, например, если считать при линейном выполнении 10000 запросов 
(полученных за 1 секунду) на отправку сообщений при услвии вреднего времени обработки запроса в 27мс займет: 

10000 * 27 = 270000мс или 270 секунд. 

Учитывая, что для 
обработки первоначальной нагрузки при запуске проекта будет работать 10 экземпляров сервисов с шардированием БД по групповым ключам пользователей, и будем считать, 
что нагрузка со стороны БД упадет примерно до на 70% на каждый шард, то: 

(10000 / 10) * (27 * 0.7) = 18900мс или 18 секунд. 

В случае повышения нагрузки на систему, 
подготовка и выделение ресурсов для запуска новых инстансов и шарда требует около 30 минут. И если представить, что нагрузка растет примерно на 30% в месяц в начале 
старта проекта, то в месяц у нас получится около 3-4 раз увеличения инстансов сервисов. Это поведение сложно контролируемо при нелинейных нагрузках и требует больших 
трудозатрат при мониторинге и не приемоимо в связи с не рационльным объемом используемых ресурсов. 



**Общий эффект от автоматизации в процентах**: 

На 10000 запросов в секунду: 
18900 / 2268 * 100= 883 %. 

## Определение числовых показателей для трудозатрат на разработку программных средств 
**Определение числа и сложности функциональных точек для модулей и хранилищ**

| # | Наименование | Транзакций | Данных | UFP |
|--------|------------------------|------------|--------|--------| 
| A41 | Валидировать данные | 3 | 2 | 27 | 
| A42 | Подготовить веб-шаблон | 4 | 4 | 39 | 
| A43 | Шаблонизировать | 5 | 6 | 75 | 
| **A4** | **Итого** | **12** |**12** |**141** | 


**Расчет сложности разработки методом FPA/IFPUG** 

<table> 
<tr> 
<th>Опеределение характеристик продукта</th> 
<th>Подведение итогов</th> 
</tr> 
<tr> 
<td> 

| Характеристика | Значение | 
|-----------------------------------:|----------| 
| Обмен данными | 5 | 
| Распределенная обработка | 4 | 
| Производительность (время отклика) | 4 | 
| Ограничения аппаратные | 3 | 
| Транзакционная нагрузка | 5 | 
| Взаимодействие с пользователем | 2 | 
| Эргономика | 3 | 
| Интенсивность изменения данных | 1 | 
| Сложность обработки | 3 | 
| Повторное использование | 4 | 
| Удобство инсталляции | 3 | 
| Удобство администрирования | 2 | 
| Портируемость | 4 | 
| Гибкость | 2 | 
| **Итого** | **45** | 

</td> 
<td> 

| Показатель | Значение | 
|-------------------------------------:|----------| 
| VAF | 0.79 | 
| UFP | 141 | 
| CFP | 11 | 
| DFP | 120 | 
| AFP | 111 | 
| SLOC язык Python соотнош. 50 SLOC/FP | 5550 | 
| KLOC | 6 | 

</td> 
</tr> 
</table> 



**Расчет трудозатрат на разработку "с нуля" методом COCOMO II** 

<table> 
<tr> 
<th>Опеределение факторов масштаба</th> 
<th>Опеределение множителей трудоёмкости</th> 
</tr> 
<tr> 
<td> 

| Фактор масштаба | Значение | 
|-----------------------------:|-----------| 
| опыт аналогичных разработок | 2.48 | 
| гибкость процесса | 3.04 | 
| разрешение рисков | 1.41 | 
| сработанность команды | 1.10 | 
| зрелость процессов | 4.68 | 
| **SF** | **12.71** | 
| **E** | **1.04** | 

</td> 
<td> 


| Множитель трудоёмкости | Значение | 
|-------------------------------:|-----------------| 
| квалификация персонала | 1.5 | 
| надежность продукта | 1.91 | 
| повторное использование | n/a | 
| сложность платформы разработки | 1.1 | 
| опыт персонала | 1.1 | 
| оборудование коммуникаций | 0.73 | 
| сжатие расписания | 1.13 | 
| **EM** | **5.13** | 
| **PM** | **3 чел/мес** | 
| **TDEV** | **6 мес** | 

</td> 
</tr> 
</table> 


## Вывод: 
Данная система позволяет автоматизировать процесс фиксации и записи посещаемости студентов учебных заведениях. Данная система довольна актуальна в нынешнее время. К тому же, автоматизированная система составления отчета позволит в режиме реального времени удаленно контролировать посещаемость. Вся зафиксированная информация записывается в таблицу БД, что позволит хранить историю посещений за большой период времени.