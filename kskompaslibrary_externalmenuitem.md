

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс ksKompasLibrary ](kskompaslibrary.md) > [ksKompasLibrary - методы ](kskompaslibrary_methods.md) ExternalMenuItem - Динамическая накачка меню | Scroll [ [ [ ](kskompaslibrary_externalruncommand.md "К следующему разделу")](kskompaslibrary_methods.md "На уровень выше")](kskompaslibrary_getprotectnumber.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompaslibrary.md)

Синтаксис:

BSTR ExternalMenuItem( [in] short Index, [out]short * ItemType, [out] short * Command );

Входные параметры:

| Index | \- индекс пункта меню. |
| --- | --- |
  
Выходные параметры:

| itemType | \- тип пункта меню: \- 0 - SEPARATOR (разделитель); \- 1 - MENUITEM (строка с названием пункта меню); \- 2 - POPUP (начало выпадающего подменю); \- 3 (или любое другое число) - ENDMENU (конец меню\подменю). |
| --- | --- |
| command | \- номер команды, если itemType = 1, или -1 во всех остальных случаях; |
  
Возвращаемое значение

|  | \- текст пункта меню. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |