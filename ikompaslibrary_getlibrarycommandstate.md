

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary- методы ](ikompaslibrary_methods.md) GetLibraryCommandState - Получить текущее состояние команды | Scroll [ [ [ ](ikompaslibrary_runlibrarycommand.md "К следующему разделу")](ikompaslibrary_methods.md "На уровень выше")](ikompaslibrary_getkompasconverter.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Синтаксис:

HRESULT GetLibraryCommandState( long Command, VARIANT_BOOL * Enable, long * Checked, VARIANT_BOOL * Result );

Входные параметры:

| Command | \- номер команды приложения. |
| --- | --- |
  
Выходные параметры:

| Enable | \- доступность команды, |
| --- | --- |
| Checked | \- состояние команды (нажата/отжата). |
  
Возвращаемое значение:

Не используется

Примечание:

Функция возвращает состояние команды приложения.

Функция управляет состоянием команды в меню и панелях команд приложения.

Функция вызывается, если приложение подтвердило, что поддерживает работу данного метода (см. [IKompasLibrary::IsFunctionEnable](ikompaslibrary_isfunctionenable.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |