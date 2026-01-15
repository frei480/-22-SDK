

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) Интерфейс IProcessInfoWindow | Scroll [ [ [ ](iprocessinfowindow_props.md "К следующему разделу")](ap1803662.md "На уровень выше")](iprogressbarindicator_stop.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс информационного окна процесса.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IProcessInfoWindow](iprocessinfowindow.md)

Примечание:

Интерфейс является дополнительным к интерфейсу [IProcessParam](iprocessparam.md) и позволяет создавать информационное окно, принадлежащее процессу с возможностью чтения/записи текста и управления видимостью окна, а также дополнительными свойствами.

Данный интерфейс можно получить у интерфейса IProcessParam процесса, в котором необходимо показать окно, посредством вызова метода [IUnknown::QueryInterface (const GUID far& iid, void** pif)](recomendation.md);

Подразделы:

[IProcessInfoWindow - свойства ](iprocessinfowindow_props.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |