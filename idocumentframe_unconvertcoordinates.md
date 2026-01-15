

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) UnConvertCoordinates - Преобразовать координаты документа в логические координаты экрана | Scroll [ [ [ ](idocumentframe_zoomscale.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_zoomprevnextorall.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

BOOL UnConvertCoordinates( ConvertCoordTypeEnum Type, double X, double Y, double Z, long * LX, long * LY );

Синтаксис COM :

HRESULT UnConvertCoordinates( ConvertCoordTypeEnum Type, double X, double Y, double Z, long * LX, long * LY, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Type | \- тип СК, в которой передаются координаты, |
| --- | --- |
| X, Y, Z | \- координаты в мм в СК, согласно [ConvertCoordTypeEnum](convertcoordtypeenum.md). |
  
Выходные параметры:

| LX, LY | \- координаты в экранных пикселах. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |