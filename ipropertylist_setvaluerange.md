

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertyList ](ipropertylist.md) > [IPropertyList - методы ](ipropertylist_methods.md) SetValueRange - Установить новые ограничения на значение | Scroll [ [ [ ](ipropertymultibutton.md "К следующему разделу")](ipropertylist_methods.md "На уровень выше")](ipropertylist_setcurrentbyindex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ipropertylist.md)

Синтаксис Automation:

BOOL SetValueRange (const VARIANT& minVal, const VARIANT& maxVal);

Синтаксис COM:

HRESULT SetValueRange ([in] VARIANT minVal, [in] VARIANT maxVal, [out, retval] VARIANT_BOOL * pVal);

Входные параметры:

| minVal | \- минимальное допустимое значение (тип данных long или double), |
| --- | --- |
| maxVal | \- максимальное допустимое значение (тип данных long или double). |
  
Примечание:

Тип данных максимального и минимального допустимого значения определяется типом элемента управления из перечисления [ControlTypeEnum](controltypeenum.md):

•для типа ksControlListInt используется тип long,

•для типа ksControlListReal используется тип double,

•для типа ksControlListStr ограничения на значение не накладываются,

•для типа ksControlListLength используется тип double,

•для типа ksControlListAngle используется тип double.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |