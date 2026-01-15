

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Менеджер выбора (подсветки) объектов (Интерфейсы ksChooseMng, IChooseMng) ](kschoosemng.md) > [IChooseMng- методы ](kschoosemng_methods.md) IsChoosen - Получить признак подсвеченности (выбора) объекта | Scroll [ [ [ ](kschoosemng_last.md "К следующему разделу")](kschoosemng_methods.md "На уровень выше")](kschoosemng_getobjecttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kschoosemng.md)

Синтаксис Automation:

BOOL IsChoosen (LPDISPATCH obj);

Синтаксис COM:

BOOL IsChoosen (LPUNKNOWN obj);

Входной параметр:

| obj | \- указатель на интерфейс IDispatch или IUnknown. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- объект подсвечен, |
| --- | --- |
| FALSE | \- объект не подсвечен. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |