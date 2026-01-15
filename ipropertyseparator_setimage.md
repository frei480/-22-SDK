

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Работа с Панелью свойств ](ap2037561.md) > [Интерфейс IPropertyControl ](ipropertycontrol.md) > [IPropertyControl - свойства ](ipropertycontrol_props.md) > [Интерфейс IPropertySeparator ](ipropertyseparator.md) > [IPropertySeparator - методы ](ipropertyseparator_methods.md) SetImage - Установить изображение | Scroll [ [ [ ](ipropertyslidebox.md "К следующему разделу")](ipropertyseparator_methods.md "На уровень выше")](ipropertyseparator_methods.md "К предыдущему разделу") |
| --- | --- |
  
Функция не поддерживается

[Интерфейс...](ipropertyseparator.md)

Синтаксис Automation:

BOOL SetImage (VARIANT idBmp, VARIANT hInstance);

Синтаксис COM:

HRESULT SetImage ([in]VARIANT idBmp,

[in]VARIANT hInstance,

[out, retval] VARIANT_BOOL* pVal);

Входные параметры:

| idBmp | \- идентификатор значка в файле ресурсов (тип данных long) или полный путь к bmp файлу значка (тип данных BSTR), |
| --- | --- |
| hInstance | \- HINSTANCE модуля, в котором находится изображение. |
  
Возвращаемое значение:

|  | Результат выполнения метода. |
| --- | --- |
  
Примечание:

Если значок задается в виде идентификатора, то должен быть задан dll-модуль hInstance, в ресурсах которого лежит этот значок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |