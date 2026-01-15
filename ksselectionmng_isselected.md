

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Менеджер выделенных объектов (Интерфейсы ksSelectionMng, ISelectionMng) ](ksselectionmng.md) > [ISelectionMng - методы ](ksselectionmng_methods.md) IsSelected - Определить, выделен ли объект | Scroll [ [ [ ](ksselectionmng_last.md "К следующему разделу")](ksselectionmng_methods.md "На уровень выше")](ksselectionmng_getobjecttype.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksselectionmng.md)

Синтаксис Automation:

BOOL IsSelected (LPDISPATCH obj);

Синтаксис COM:

BOOL IsSelected (LPUNKNOWN obj);

Входной параметр:

| obj | \- указатель на интерфейс IDispatch или IUnknown выделенного объекта. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- объект выделен, |
| --- | --- |
| FALSE | \- объект не выделен. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |