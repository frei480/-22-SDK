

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Пример простейшей программы в среде VB, оформленной в виде ActiveX библиотеки КОМПАС ](simple_sample_ax.md) > [Функции ](cr154576.md) ExternalMenuItem - Получить строку меню для создания меню в виде строк | Scroll [ [ [ ](externalgettoolbarid.md "К следующему разделу")](cr154576.md "На уровень выше")](externalgetimage.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](externalmenuitem_sample.md)

TAutoString ExternalMenuItem (short number,

short * itemType,

short * command);

Синтаксис Visual Basic:

Public Function ExternalMenuItem (ByVal number As Integer,

itemType As Integer,

command As Integer) As String

Параметры:

number - счетчик строк

itemType - тип строки

(0 - SEPARATOR (разделитель);

1 - MENUITEM (строка с названием пункта меню);

2 - POPUP (начало выпадающего подменю);

3 (или любое другое число) - ENDMENU (конец меню\подменю).

command - номер команды, если itemType = 1,

или -1 во всех остальных случаях

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |