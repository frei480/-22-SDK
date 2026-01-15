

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Массив объектов модели(Интерфейсы ksEntityCollection и IEntityCollection) ](ksentitycollection.md) > [ksEntityCollection - методы ](ksentitycollection_methods.md) AddBefore - Добавить объект перед указанным объектом в массиве | Scroll [ [ [ ](ksentitycollection_clear.md "К следующему разделу")](ksentitycollection_methods.md "На уровень выше")](ksentitycollection_addat.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksentitycollection.md)

Синтаксис Automation:

BOOL AddBefore (LPDISPATCH entity,

LPDISPATCH base);

Синтаксис COM:

BOOL AddBefore (LPENTITY entity,

LPENTITY base);

Входные параметры:

| entity | \- интерфейс добавляемого элемента [ksEntity](ksentity.md) или [IEntity](ksentity.md), |
| --- | --- |
| base | \- интерфейс базового объекта ksEntity или IEntity (не должен быть 0). |
  
Возвращаемое значение:

Функция возвращает TRUE в двух случаях:

•Если при работе с динамическим массивом объектов модели (метод [EntityCollection](ksdocument3d_entitycollection.md)) checkEntity - признак проверки для вновь добавляемых объектов на NULL - имеет значение FALSE (т.е. в массив можно добавить NULL).

•Если при работе с динамическим массивом объектов модели checkEntity имеет значение TRUE (т.е. в массив нельзя добавить NULL) и объект - не NULL.

Функция возвращает FALSE, если при работе с динамическим массивом объектов модели checkEntity имеет значение TRUE (т.е. в массив нельзя добавить NULL) и объект - NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |