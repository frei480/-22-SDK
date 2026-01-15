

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationBaseObjects ](ispecificationbaseobjects.md) > [ISpecificationBaseObjects - методы ](ispecificationbaseobjects_methods.md) GetSpecificationObjectsForGeom - По геометрии получить массив объектов спецификации в виде SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](ispecificationcolumnitems.md "К следующему разделу")](ispecificationbaseobjects_methods.md "На уровень выше")](ispecificationbaseobjects_copyspecificationobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationbaseobjects.md)

Синтаксис Automation:

VARIANT GetSpecificationObjectsForGeom( VARIANT PGeom,

VARIANT_BOOL Equal,

long SectionNumb,

double AttrNumb );

Синтаксис COM:

HRESULT GetSpecificationObjectsForGeom( [in]VARIANT PGeom,

[in]VARIANT_BOOL Equal,

[in] long SectionNumb,

[in] double AttrNumb,

[out, retval] VARIANT* PVal );

Входные параметры:

| PGeom | \- Массив SafeArray типа VT_ARRAY | VT_DISPATCH объектов геометрии, |
| --- | --- |
| Equal | \- флаг типа BOOL TRUE - полное совпадение геометрии, FALSE - частичное совпадение геометрии, |
| SectionNumb | \- номер раздела объектов СП, |
| AttrNumb | \- номер типа атрибута объектов СП или 0. |
  
Возвращаемое значение:

|  | \- Массив SafeArray типа VT_ARRAY | VT_DISPATCH объектов спецификации. |
| --- | --- |
  
Примечание:

1\. По присланной геометрии получить массив базовых объектов спецификации, содержащих эту геометрию. У базового объекта СП может быть установлена геометрия, которая ассоциируется с данным объектом.

Для 2D документа это массив IDrawingObject.

Для 3D документа это массив объектов:

•IPart7 (может быть один компонент),

•IBody7 (тела верхнего уровня сборки),

•IPositionLeader (обозначения позиций верхнего уровня сборки).

Получить массив объектов можно всегда.

2\. Если геометрия должна совпадать полностью, нужно передать параметр Equal=TRUE.

3\. Поиск можно ограничить объектами определенного раздела, если указать номер раздела объектов.

4\. Поиск можно ограничить объектами определенного типа атрибута.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |