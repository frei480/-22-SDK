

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksGetSpcObjectColumnTextAlign - Получить выравнивание для текста колонки объекта спецификации | Scroll [ [ [ ](ksgetspcobjectcolumnvalues.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetspcobjectcolumntextw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksGetSpcObjectColumnTextAlign](ksspecification_ksgetspcobjectcolumntextalign.md).

Синтаксис:

int ksGetSpcObjectColumnTextAlign (reference spcObj,

int columnNumber,

int lineIndex);

Входной параметр:

| spcObj | \- указатель на объект спецификации, |
| --- | --- |
| columnNumber | \- номер колонки, начиная с 1, |
| lineIndex | \- индекс строки текста. |
  
Возвращаемое значение:

|  | \- Способ выравнивания в ячейке. |
| --- | --- |
  
Примечания:

Значение переменной align может принимать значения:

– 0 - Выравнивание влево,

– 1 - Выравнивание по центру,

– 2 - Выравнивание вправо,

– 3 - Выравнивание по ширине.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |