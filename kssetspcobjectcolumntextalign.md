

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetSpcObjectColumnTextAlign - Установить выравнивание для текста колонки объекта спецификации | Scroll [ [ [ ](kssetspcperformancename.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssetspcobjectcolumntextw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjectSummaryCount](ksspecification_ksgetspcobjectsummarycount.md).

Синтаксис:

int ksSetSpcObjectColumnTextAlign (reference spcObj,

int columnNumber,

int lineIndex,

int align );

Входной параметр:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| columnNumber | \- номер колонки, начиная с 1, |
| lineIndex | \- индекс строки текста, |
| align | \- выравнивание. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

Значение переменной align может принимать значения:

– 0 - Выравнивание влево

– 1 - Выравнивание по центру

– 2 - Выравнивание вправо

– 3 - Выравнивание по ширине

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |