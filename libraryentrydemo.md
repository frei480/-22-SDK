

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа DLL ](cr92212.md) > [Пример простейшей программы в среде VC++, оформленной в виде библиотеки КОМПАС ](simple_sample.md) > [Функции ](cr71826.md) LIBRARYENTRYDEMO - Головная функция библиотеки (демонстрационный режим) | Scroll [ [ [ ](libraryentrydemoex.md "К следующему разделу")](cr71826.md "На уровень выше")](libinterfacenotifyentry.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](libraryentry_example.md)

Синтаксис:

extern "C" void far _export pascal LIBRARYENTRYDEMO (UINT Comm)

Входной параметр:

| сomm | \- идентификатор выбранной команды. |
| --- | --- |
  
Описание:

Если задан демонстрационный режим работы (демоверсия КОМПАС), эта функция (если она найдена в библиотеке) будет вызываться вместо функции [LIBRARYENTRY](libraryentry.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |