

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) > [Сервисные функции ](ag92071.md) ksGetSystemVersion - Получить номер версии системы | Scroll [ [ [ ](kompasobject_ksgetsystemprofilestring.md "К следующему разделу")](ag92071.md "На уровень выше")](kompasobject_ksgetrelativepathfromsystempath.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)..

Аналог данного метода при использовании API экспортных функций - [ksGetSystemVersion](ksgetsystemversion.md).

Синтаксис Automation:

long ksGetSystemVersion (long* iMajor,

long* iMinor,

long* iRelease,

long* iBuild);

Выходные параметры:

| iMajor | \- старшее слово версии, |
| --- | --- |
| iMinor | \- младшее слово версии, |
| iRelease | \- номер выпуска внутри одной версии, |
| iBuild | \- номер сборки внутри одного выпуска. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Пример:

Для версии 5.4 Release 2 Build 1

iMajor = 5

iMinor = 4

iRelease = 2

iBuild = 1

Примечание:

Любой из указателей может быть равен 0, тогда соответствующее ему значение не выдается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |