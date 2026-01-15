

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс ksKompasLibrary ](kskompaslibrary.md) > [ksKompasLibrary - методы ](kskompaslibrary_methods.md) GetDisableReason - Получить описание причины недоступности команды | Scroll [ [ [ ](kskompaslibrary_gethelpfile.md "К следующему разделу")](kskompaslibrary_methods.md "На уровень выше")](kskompaslibrary_fillcontextpanel.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompaslibrary.md)

Синтаксис:

BSTR GetDisableReason( long Command );

Входные параметры:

| Command | \- номер команды приложения. |
| --- | --- |
  
Возвращаемое значение:

|  | \- строка-пояснение с причиной недоступности команды. |
| --- | --- |
  
Примечание:

Строка удаляется функцией SysFreeString.

Функция вызывается, если приложение в функции [IKompasLibrary::GetLibraryCommandState](ikompaslibrary_getlibrarycommandstate.md) сделало команду недоступной.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |