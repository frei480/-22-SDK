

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) SetZoomScale - Растянуть изображение окна | Scroll [ [ [ ](idocumentframe_zoom.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_setgabaritmodifying.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

BOOL SetZoomScale( double X, double Y, double Scale, BOOL ViewParam );

Синтаксис COM :

HRESULT SetZoomScale( double X, double Y, double Scale, BOOL ViewParam, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| X, Y | \- Координаты точки центра, |
| --- | --- |
| Scale | \- Масштаб, |
| ViewParam | \- TRUE - координаты заданы в системе координат текущего вида, \- FALSE - координаты заданы в системе координат листа. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |