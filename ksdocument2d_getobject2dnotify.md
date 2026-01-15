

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) GetObject2DNotify - Получить интерфейс источника событий для 2D документов | Scroll [ [ [ ](ksdocument2d_getobject2dnotifyresult.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_getfragment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Синтаксис Automation:

ksObject2DNotify * GetObject2DNotify (long objType);

Входные параметры:

| objType | \- объекты, для которых предназначен данный интерфейс событий. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс источника событий [Object2DNotify](object2dnotify.md). |
| --- | --- |
  
Примечание:

Значением objType является либо [тип объекта](objtypes.md) (ALL_OBJ...AXISLINE_OBJ, VIEW_OBJ), либо указатель на объект.

•Если задан тип объекта, события генерируются для всех объектов этого типа.

•Если задан указатель на объект, события генерируются только для этого объекта.

•Если задан тип объектов ALL_OBJ, события генерируются для всех объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |