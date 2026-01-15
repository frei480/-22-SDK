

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) Интерфейс IApplication | Scroll [ [ [ ](iapplication_props.md "К следующему разделу")](ap1782828.md "На уровень выше")](ikompascollection_count.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс приложения КОМПАС-3D.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IApplication](iapplication.md)

[IAttrTypeMng](iattrtypemng.md)

[IPropertyMng](ipropertymng.md)

Примечание:

1\. Приложение КОМПАС-3D регистрируется с ProgID «KOMPAS.Application.7».

2\. После запуска приложения из-под внешнего контроллера оно работает в слепом режиме. Чтобы оно стало видимым, нужно установить свойству [IApplication::Visible](iapplication_visible.md) значение TRUE.

3\. Данный интерфейс приложения можно получить у любого объекта с помощью свойства [IKompasAPIObject::Application](ikompasapiobject_application.md).

4\. Интерфейс приложения может быть создан следующими способами:

•в С с помощью функций HINSTANCE LoadLibrary(LibFileName), GetProcAddress, CreateKompasApplication(), пример создания интерфейса реализован в функции GetNewKompasAPI() - SDK\VisualC: Gayka1, Step12, Cube;

•в Delphi с помощью функции CreateKompasApplication, пример создания интерфейса реализован в функции GetNewKompasAPI() - SDK\Pascal\Delphi: Gayka1, Step12, Cube;

•в VBasic с помощью функции ksGetApplication7, пример создания интерфейса реализован в SDK\Basic: Gayka1, events.

5\. Посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md) у данного интерфейса можно получить дополнительные интерфейсы [IAttrTypeMng,](iattrtypemng.md)[IPropertyMng](ipropertymng.md) и [IApplicationLicenseManager](iapplicationlicensemanager.md).

Подразделы:

[IApplication - свойства ](iapplication_props.md)

[IApplication - методы ](iapplication_methods.md)

[IApplication - события ](iapplication_events.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |