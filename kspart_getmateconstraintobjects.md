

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetMateConstraintObjects - Получить массив зависимых объектов для повторного редактирования детали | Scroll [ [ [ ](ipart_getmathematic3d.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_calcmassinertiaproperties.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

LPDISPATCH GetMateConstraintObjects();

Синтаксис COM:

LPENTITYCOLLECTION GetMateConstraintObjects();

Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntityCollection](ksentitycollection.md) или [IEntityCollection](ksentitycollection.md). |
| --- | --- |
  
Примечание:

Функция работает в сборке. Массив объектов формируется в результате работы функции [UserGetPlacementAndEntity](ksdocument3d_usergetplacementandentity.md) для данной детали. Как правило, на указанные в процессе объекты накладываются сопряжения с объектами данной детали. Если массив сохранить, то при повторном входе в процесс связанные объекты будут выделены.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |