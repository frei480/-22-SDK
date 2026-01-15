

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Математическая кривая в трехмерном пространстве (Интерфейсы ksCurve3D, ICurve3D) ](kscurve3d.md) > [Параметры трехмерных NURBS (Интерфейсы ksNurbs3dParam,INurbs3dParam) ](ksnurbs3dparam.md) > [Массив точек для трехмерных NURBS (Интерфейсы ksNurbsPoint3dCollection, INurbsPoint3dCollection) ](ksnurbspoint3dcollection.md) > [INurbsPoint3dCollection - методы ](ksnurbspoint3dcollection_methods.md) AddAt - Добавить объект с заданным индексом в массив | Scroll [ [ [ ](ksnurbspoint3dcollection_addbefore.md "К следующему разделу")](ksnurbspoint3dcollection_methods.md "На уровень выше")](ksnurbspoint3dcollection_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbspoint3dcollection.md)

Синтаксис Automation:

BOOL AddAt (LPDISPATCH obj, long index);

Синтаксис COM:

BOOL AddAt (LPNURBSPOINT3DPARAM obj, long index);

Входные параметры:

| obj | \- указатель на интерфейс [ksNurbsPoint3dParam](ksnurbspoint3dparam.md) или [INurbsPoint3dParam](ksnurbspoint3dparam.md) параметров точки для трехмерной NURBS, |
| --- | --- |
| index | \- индекс в массиве. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Указатель на интерфейс добавляемого объекта obj не должен быть равен 0.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |