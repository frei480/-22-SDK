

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument1 ](ikompasdocument1.md) > [IKompasDocument1 - методы ](ikompasdocument1_methods.md) ViewEditAttr - Открыть диалог для просмотра атрибутов объекта | Scroll [ [ [ ](ikompasdocument1_writemetadatatofile.md "К следующему разделу")](ikompasdocument1_methods.md "На уровень выше")](ikompasdocument1_setchanged.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument1.md)

Синтаксис Automation:

BOOL ViewEditAttr( OLE_HANDLE HWnd,

VARIANT Objects );

Синтаксис COM:

HRESULT ViewEditAttr( OLE_HANDLE HWnd,

VARIANT Objects,

BOOL * Result );

Входные параметры:

| HWnd | \- дескриптор главного окна КОМПАС (можно получить с помощью функции [GetHWindow](gethwindow.md), |
| --- | --- |
| Objects | \- объект или массив объектов, атрибуты которых нужно просмотреть ( VARIANT типа VT_DISPATCH или VT_ARRAY | VT_DISPATCH ). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет вывести диалог для просмотра атрибутов объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |