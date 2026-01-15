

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetObject3DNotify - Получить объект обработки событий для объектов 3D документов | Scroll [ [ [ ](kspart_getobject3dnotifyresult.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getobjectbyname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

ksObject3DNotify * GetObject3DNotify (long objType, LPDISPATCH obj);

Входные параметры:

| Obj | \- указатель на объект, |
| --- | --- |
| objType | \- [тип объекта](obj3dtype.md) (o3d_unknown...o3d_sketch, o3d_axis2Planes...o3d_thread, o3d_part, o3d_feature). |
  
Возвращаемое значение:

|  | \- указатель на интерфейс источника событий [Object3DNotify](object3dnotify.md). |
| --- | --- |
  
Примечание:

Если задан указатель на объект, события генерируются только для этого объекта. Если задан тип объекта, события генерируются для всех объектов этого типа. Если задан тип o3d_unknown, события генерируются для всех объектов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |