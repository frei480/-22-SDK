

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс ksKompasLibrary ](kskompaslibrary.md) > [ksKompasLibrary - методы ](kskompaslibrary_methods.md) LibraryCommandState - Динамическая накачка меню | Scroll [ [ [ ](kskompaslibraryfunctionenum.md "К следующему разделу")](kskompaslibrary_methods.md "На уровень выше")](kskompaslibrary_libinterfacenotifydisconnect.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompaslibrary.md)

Синтаксис:

VARIANT_BOOL LibraryCommandState( long Command, VARIANT_BOOL * Enable, long * Checked );

Входные параметры:

| Command | \- номер команды приложения. |
| --- | --- |
  
Выходные параметры:

| Enable | \- доступность команды. |
| --- | --- |
| Checked | \- состояние команды (нажата/отжата). |
  
Возвращаемое значение:

Не используется

Примечание:

Функция возвращает состояние команды приложения.

Функция управляет состоянием команды в меню и панелях команд приложения.

Если библиотека в каких-то случаях делает команды недоступными, рекомендуется реализовать также метод [IKompasLibrary::GetDisableReason](ikompaslibrary_getdisablereason.md), где требуется возвращать строку-подсказку с причиной недоступности команды.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |