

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument2D1 ](ikompasdocument2d1.md) > [IKompasDocument2D1 - методы ](ikompasdocument2d1_methods.md) FindObject - Найти объект, ближайший к заданной точке, удовлетворяющий параметрам поиска | Scroll [ [ [ ](ikompasdocument2d1_findobjects.md "К следующему разделу")](ikompasdocument2d1_methods.md "На уровень выше")](ikompasdocument2d1_getobjectbyid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument2d1.md)

Синтаксис Automation:

LPDISPATCH FindObject( double X, double Y, double Limit, IFindObjectParameters * Param );

Синтаксис COM:

HRESULT FindObject( double X, double Y, double Limit, IFindObjectParameters * Param, IDrawingObject * * Result );

Возвращаемое значение:

|  | \- указатель на интерфейс объекта [IDrawingObject](idrawingobject.md). |
| --- | --- |
  
Входные параметры:

| X | \- первая координата точки, |
| --- | --- |
| Y | \- вторая координата точки, |
| Limit | \- предел поиска и найденное расстояние, |
| Param | \- параметры поиска объектов [IFindObjectParameters](ifindobjectparameters.md). |
  
Примечание:

Для поиска объектов в точке могут быть заданы расширенные параметры поиска.

Интерфейс расширенных параметров поиска [IFindObjectParameters](ifindobjectparameters.md) можно получить с помощью метода [IKompasDocument1::GetInterface](ikompasdocument1_getinterface.md) в 2D - документах при использовании константы ksObjectFindObjectParameters.

Если расширенные параметры поиска не требуются, необходимо передать NULL в функцию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |