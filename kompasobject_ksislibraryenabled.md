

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksIsLibraryEnabled - Проверить защиту библиотеки фрагментов и моделей | Scroll [ [ [ ](kompasobject_ksismodule3dactive.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksiskompascommandenable.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksIsLibraryEnabled](ksislibraryenabled.md).

Синтаксис Automation:

long ksIsLibraryEnabled(BSTR libName);

Входные параметры:

| libName | \- имя библиотеки либо полное, либо относительно папки LIBS. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- выполнить библиотеку можно, |
| --- | --- |
| 0 | \- выполнить библиотеку нельзя. |
  
Примечание:

Функция применима для библиотек rtw, библиотек фрагментов lfr, библиотек моделей l3d

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |