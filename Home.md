## Task

Реализовать согласно варианту для задания 2 следующие виды диаграмм:
  * диаграмма вариантов использования, включая пример текстового сценария для одного из вариантов использования
  * диаграмма деятельности
  * диаграмма классов
  * диаграмма последовательности
  * диаграмма компонентов

## Diagrams

### Use-case

![Use-case diagram of products console application](https://github.com/LisaShymkovich/BSU_TPMP_Lab4_Diagrams/blob/main/UseCase.png)

### Use-case Scenarios


<b id="docs-internal-guid-a808b1ec-7fff-6538-b1ba-9f1d098da5fa" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">

Вариант использования: | Выполнить поиск пациента
-- | --
Контекст использования: | Врач осуществляет поиск пациента в системе
Область: | Система
Уровень: | Цель врача
Основной актёр: | Врач
Предусловие: | нет
Успешное постусловие: | Пациент найден в системе
Минимальные гарантии: | Пациент не найден в системе
Триггер: | Окно взаимодействия с системой


#### Основной сценарий:
1. Врач вводит в систему ID ФИО студента
2. Врач запускает поиск пациента 
3. Система осуществляет поиск по всем пациентам
4. Система предоставляет врачу информацию о проведенном поиске  
#### Расширения:
      3.1. Система не находит пациента 
           3.1.1 Система уведомляет об ошибке 
Возврат сценария на пункт 1

### Activity

![Activity diagram](https://github.com/LisaShymkovich/BSU_TPMP_Lab4_Diagrams/blob/main/Activity.png)

### Class

![Class diagram of a product](https://github.com/LisaShymkovich/BSU_TPMP_Lab4_Diagrams/blob/main/Class.png)

### Sequence

![Sequence diagram](https://github.com/LisaShymkovich/BSU_TPMP_Lab4_Diagrams/blob/main/Sequence.png)

### Component

![Component diagram](https://github.com/LisaShymkovich/BSU_TPMP_Lab4_Diagrams/blob/main/Component.png)

