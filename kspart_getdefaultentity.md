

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) GetDefaultEntity - Получить указатель на интерфейс объекта, создаваемого системой по умолчанию | Scroll [ [ [ ](kspart_getdensity.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getcountobj.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

LPDISPATCH GetDefaultEntity (short objType);

Синтаксис COM:

LPENTITY GetDefaultEntity (short objType);

Входной параметр :

| objType | \- тип объекта. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс [ksEntity](ksentity.md) или [IEntity](ksentity.md). |
| --- | --- |
  
Типы объектов (objType):

| o3d_planeXOY | 1 | \- плоскость XOY |
| --- | --- | --- |
| o3d_planeXOZ | 2 | \- плоскость XOZ |
| o3d_planeYOZ | 3 | \- плоскость YOZ |
| o3d_pointCS | 4 | \- точка начала системы координат |
| o3d_axisOX | 71 | \- ось OX |
| o3d_axisOY | 72 | \- ось OY |
| o3d_axisOZ | 73 | \- ось OZ |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |