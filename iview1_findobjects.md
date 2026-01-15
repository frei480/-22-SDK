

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс IView1 ](iview1.md) > [IView1 - методы ](iview1_methods.md) FindObjects - Найти объекты в заданной точке, удовлетворяющие параметрам поиска | Scroll [ [ [ ](iview1_isviewpointinbreakview.md "К следующему разделу")](iview1_methods.md "На уровень выше")](iview1_findobject.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iview1.md)

Синтаксис Automation:

VARIANT FindObjects( double X, double Y, double Limit, IFindObjectParameters * Param );

Синтаксис COM :

HRESULT FindObjects( double X, double Y, double Limit, IFindObjectParameters * Param, VARIANT * Result );

Возвращаемое значение:

| VARIANT | \- объект типа VARIANT на безопасный массив SAFEARRAY: VT_ARRAY | VT_DISPATCH. |
| --- | --- |
  
Входные параметры:

| X | \- первая координата точки, |
| --- | --- |
| Y | \- вторая координата точки, |
| Limit | \- предел поиска и найденное расстояние, |
| Param | \- параметры поиска объектов [IFindObjectParameters](ifindobjectparameters.md). |
  
Примечание:

Для поиска объектов в точке могут быть заданы расширенные параметры поиска.

Интерфейс расширенных параметров поиска [IFindObjectParameters](ifindobjectparameters.md) можно получить с помощью метода [IKompasDocument1::GetInterface;](ikompasdocument1_getinterface.md) в 2D документах при использовании константы ksObjectFindObjectParameters.

Если расширенные параметры поиска не требуются, необходимо передать NULL в функцию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |