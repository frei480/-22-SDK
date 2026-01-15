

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Feature - методы ](ksfeature_methods.md) EntityCollection - Получить массив объектов (грани, ребра, вершины) | Scroll [ [ [ ](ksfeature_getobject.md "К следующему разделу")](ksfeature_methods.md "На уровень выше")](ksfeature_bodycollection.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksfeature.md)

Синтаксис Automation:

ksEntityCollection * EntityCollection (short objType);

Синтаксис COM:

LPENTITYCOLLECTION EntityCollection (short objType);

Входные параметры:

| objType | \- [тип объектов](obj3dtype.md) (грани, ребра, вершины). |
| --- | --- |
  
Возвращаемое значение:

| указатель на интерфейс [ksEntityCollection](ksentitycollection.md) или [IEntityCollection](ksentitycollection.md) | \- в случае успеха, |
| --- | --- |
| NULL | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |