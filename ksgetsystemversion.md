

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Сервисные функции ](serv_fncts_common.md) ksGetSystemVersion - Получить версию системы | Scroll [ [ [ ](ksgetlibrarystatus.md "К следующему разделу")](serv_fncts_common.md "На уровень выше")](ksgetsystemprofilestringw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetsystemversion_example.md)

Аналог данной функции при использовании Automation - метод [KompasObject::ksGetSystemVersion](kompasobject_ksgetsystemversion.md).

Синтаксис:

void ksGetSystemVersion (int *iMajor, int *iMinor, int *iRelease, int *iBuild);

Выходные параметры:

| iMajor | \- старшее слово версии, |
| --- | --- |
| iMinor | \- младшее слово версии, |
| iRelease | \- номер выпуска внутри одной версии, |
| iBuild | \- номер сборки внутри одного выпуска. |
  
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