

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksConvertLangWindowEx - Конвертировать окно с входящими дочерними окнами в соответствии с текущим словарем | Scroll [ [ [ ](kompasobject_ksconvertlangwindowex2.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksconvertlangwindow.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании экспортных функций [ksConvertLangWindowEx](ksconvertlangwindowex.md).

Синтаксис Automation:

BOOL ksConvertLangWindowEx (long hWnd,

long hInstance,

BSTR dlgID);

Входной параметр:

| hWnd | \- дескриптор окна, |
| --- | --- |
| hInstance | \- HINSTANCE модуля, в котором находится переводимый диалог, |
| dlgID | \- имя ресурса диалога. |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Функция устарела. Использование данной функции может привести к ошибке в библиотеке, собранной с конфигурацией x64. Рекомендуется использовать функцию [KompasObject::ksConvertLangWindowEx2](kompasobject_ksconvertlangwindowex2.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |