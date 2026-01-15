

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Интерфейс массива атрибутов объектов модели (Интерфейсы ksAttribute3DCollection, IAttribute3DCollection) ](ksattribute3dcollection.md) > [Работа с атрибутами объектов модели (Интерфейсы ksAttribute3D, IAttribute3D) ](ksattribute3d.md) > [IAttribute3D - методы ](ksattribute3d_methods.md) FeatureCollection - Получить массив объектов заданного типа, имеющих данный атрибут | Scroll [ [ [ ](ksattribute3d_getnametype.md "К следующему разделу")](ksattribute3d_methods.md "На уровень выше")](ksattribute3d_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksattribute3d.md)

Синтаксис Automation:

ksFeatureCollection* FeatureCollection(int objType);

Синтаксис COM:

LPFEATURECOLLECTION FeatureCollection(int objType);

Входные параметры:

| objType | \- [тип трехмерного объекта](obj3dtype.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс [ksFeatureCollection](ksfeaturecollection.md). | \- массив, содержащий объекты дерева построений, на которые установлен данный атрибут, и которые имеют заданный тип. |
| --- | --- |
  
Примечание:

Если objType = o3d_unknown - выдавать все объекты.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |