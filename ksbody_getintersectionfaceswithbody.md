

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейс массива трехмерных тел (Интерфейсы ksBodyCollection, IBodyCollection) ](ksbodycollection.md) > [Трехмерное тело (Интерфейсы ksBody, Body) ](ksbody.md) > [IBody - методы ](ksbody_methods.md) GetIntersectionFacesWithBody - Определить взаимодействующие грани при пересечении данного тела с другим | Scroll [ [ [ ](ksbody_issolid.md "К следующему разделу")](ksbody_methods.md "На уровень выше")](ksbody_getgabarit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksbody.md)

Синтаксис Automation:

BOOL GetIntersectionFacesWithBody (LPDISPATCH otherBody, VARIANT * intersectionFaces1,

VARIANT * intersectionFaces2,

VARIANT * connectedFaces1,

VARIANT * connectedFaces2);

Синтаксис COM:

BOOL GetIntersectionFacesWithBody (LPBODY otherBody, VARIANT * intersectionFaces1,

VARIANT * intersectionFaces2,

VARIANT * connectedFaces1,

VARIANT * connectedFaces2).

Входные параметры:

| otherBody | \- второе тело. |
| --- | --- |
  
Выходные параметры:

| intersectionFaces1 | \- пересекаемые грани первого тела, |
| --- | --- |
| intersectionFaces2 | \- пересекаемые грани второго тела, |
| connectedFaces1 | \- совпадающие грани первого тела, |
| connectedFaces2 | \- совпадающие грани второго тела. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Пересекаемые и совпадающие грани возвращаются в VARIANT-е так:

•Если грань одна, то VARIANT заполняется как VT_DISPATH в автоматизации и VT_UNKNOVN в COM.

•Если граней несколько, то VARIANT заполняется как массив SafeArray типа VT_ARRAY | VT_DISPATH в автоматизации и VT_ARRAY | VT_UNKNOVN в COM.

Количество граней в массивах intersectionFaces1 и intersectionFaces2 совпадают и образуют пары, т.е. грань с индексом i из массива intersectionFaces1 пересекается с гранью i из массива intersectionFaces2.

Одна и та же грань может встречаться в массиве несколько раз, если она пересекается с несколькими гранями.

Так же заполняются и массивы connectedFaces1 и connectedFaces2.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |