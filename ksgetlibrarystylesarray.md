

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Функции настройки документа и работы со стилями ](doc_tunes_fncts.md) > [Стили ](doc_styles_fncts.md) ksGetLibraryStylesArray - Получить указатель на динамический массив стилей | Scroll [ [ [ ](ksgetlibrarystylesarrayw.md "К следующему разделу")](doc_styles_fncts.md "На уровень выше")](ksdeletestylefromdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetlibrarystylesarray_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksGetLibraryStylesArray](kompasobject_ksgetlibrarystylesarray.md).

Синтаксис:

reference ksGetLibraryStylesArray (char * libraryName,

unsigned char libraryType);

Входные параметры:

| libraryName | \- полное имя библиотеки стилей, |
| --- | --- |
| libraryType | \- [тип библиотеки стиля](ltypes.md). |
  
Возвращаемое значение:

| указатель на динамический массив LIBRARY_STYLE_ARR стилей заданного типа. | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание.

При использовании Unicode следует использовать функцию [ksGetLibraryStylesArrayW](ksgetlibrarystylesarrayw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |