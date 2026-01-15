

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Создание видов ](bt1730395.md) ksCreateSheetStandartViews - Создать стандартные ассоциативные виды | Scroll [ [ [ ](bt1732273.md "К следующему разделу")](bt1730395.md "На уровень выше")](ksdocument2d_kscreatesheetsectionview.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateSheetStandartViews](kscreatesheetstandartviews.md).

Синтаксис Automation:

BOOL ksCreateSheetStandartViews (LPDISPATCH par, long bitVector, double dx, double dy);

Входные параметры:

| par | \- указатель на интерфейс [ksAssociationViewParam](ksassociationviewparam.md) параметров ассоциативного вида, |
| --- | --- |
| bitVector | \- набор [типов](standartviewtypes.md), которые нужно создать, |
| dx | \- расстояние между видами по горизонтали, |
| dy | \- расстояние между видами по вертикали. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Последний из созданных видов становится текущим.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |