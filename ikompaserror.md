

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Информация об ошибках ](ap1713366.md) Интерфейс IKompasError | Scroll [ [ [ ](ikompaserror_props.md "К следующему разделу")](ap1713366.md "На уровень выше")](ap1713366.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс информации об ошибке системы КОМПАС.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasError](ikompaserror.md)

Описание:

1\. Позволяет получить информацию об ошибке, возникшей при работе API системы КОМПАС.

2\. Системные ошибки описаны двумя перечислениями: [Ошибки API ErrorType](errortype.md) и [Ошибки 3D API ErrorType3d](errortype3d.md)

В случае возникновения фатальных ошибок большинство методов интерфейсов и экспортных функций API КОМПАС выполняться не будут.

Если в результате работы библиотеки возникает ошибка, то ее можно снять вызовом одного из следующих свойств и методов: [Description](ikompaserror_description.md), [Report](ikompaserror_report.md) или[ Clear](ikompaserror_clear.md). Если указанные свойства и методы не вызывались, сообщение об ошибке будет автоматически выведено после завершения выполнения команды библиотеки.

Примечание:

Данный интерфейс может быть получен от интерфейса приложения [IApplication](iapplication.md) с помощью свойства [IApplication::KompasError](iapplication_kompaserror.md).

Подразделы:

[IKompasError- свойства ](ikompaserror_props.md)

[IKompasError- методы ](ikompaserror_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |