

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со стилями ](be1729661.md) > [Интерфейс IStyles ](istyles.md) > [IStyles - методы ](istyles_methods.md) AddStyleFromLibrary - Добавить стиль из библиотеки | Scroll [ [ [ ](istyles_copy.md "К следующему разделу")](istyles_methods.md "На уровень выше")](istyles_add.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](istyles.md)

Синтаксис Automation:

LPDISPATCH AddStyleFromLibrary (BSTR LibraryPath, long Id, BOOL External :

Синтаксис COM:

HRESULT AddStyleFromLibrary( BSTR LibraryPath, long Id, BOOL External, IStyle * * Result );

Возвращаемое значение:

|  | \- Указатель на интерфейс [IStyle](istyle.md) |
| --- | --- |
  
Входные параметры:

| LibraryPath | \- имя файла библиотеки стилей, |
| --- | --- |
| Id | \- номер стиля в библиотеке, |
| External | \- признак внешнего стиля. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |