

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetExternalInterface - Получить указатель внешнего интерфейса | Scroll [ [ [ ](kompasobject_ksgetlibrarystylesarray.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetselectedembodimentadditionalnumber.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetExternalInterface](ksgetexternalinterface.md).

Синтаксис Automation:

LPDISPATCH ksGetExternalInterface();

Возвращаемое значение:

|  | \- указатель на интерфейс IDispatch связи между библиотеками (приложениями). |
| --- | --- |
  
Примечание:

1\. Метод не выполняет Addref на выдаваемый интерфейс.

2\. Внешний интерфейс можно использовать для обмена данными между двумя приложениями. Первое приложение передает интерфейс при вызове метода [KompasObject::ksExecuteKompasLibraryCommandEx](kompasobject_ksexecutekompaslibrarycommandex.md).

3\. После выполнения KompasObject::ksExecuteKompasLibraryCommandEx метод ksGetExternalInterface возвращает NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |