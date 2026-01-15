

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksGetExternalInterface - Получить указатель внешнего интерфейса | Scroll [ [ [ ](ksgetlookstyle.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksexecutekompascommand.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksGetExternalInterface](kompasobject_ksgetexternalinterface.md).

Синтаксис:

LPDISPATCH ksGetExternalInterface();

Примечание:

1\. Функция не выполняет Addref на выдаваемый интерфейс.

2\. Внешний интерфейс можно использовать для обмена данными между двумя приложениями. Первое приложение передает интерфейс при вызове метода [KompasObject::ksExecuteKompasLibraryCommandEx](kompasobject_ksexecutekompaslibrarycommandex.md).

3\. После выполнения [KompasObject::ksExecuteKompasLibraryCommandEx](kompasobject_ksexecutekompaslibrarycommandex.md), функция ksGetExternalInterface возвращает NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |