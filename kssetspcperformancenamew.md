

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSetSpcPerformanceNameW - Установить отображаемое имя исполнения (Unicode) | Scroll [ [ [ ](kssetspcpropertyfill.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssetspcperformancename.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksSetSpcPerformanceName](ksspecification_kssetspcperformancename.md).

Синтаксис:

int LIB_FUNC ksSetSpcPerformanceName(int index,

int ispoln,

int blockNumber,

LPWSTR name,);

Входные параметры:

| Index | \- индекс описания СП в документе, |
| --- | --- |
| Ispoln | \- номер колонки типа "количество", начиная с 1(актуально для СП типа Б), |
| blockNumber | \- номер блока, начиная с 0 (актуально для СП типа A), |
| name | \- имя исполнения. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Для групповой спецификации A или Б у объекта спецификации может быть несколько исполнений.

2\. Количество исполнений настраивается в настройке стиля спецификации. По умолчанию имя исполнения формируется из номера исполнения: "-01", "-02" и т.д. Имя исполнения можно отредактировать вручную.

3\. Функция предназначена для получения имени исполнения.

4\. При использовании ANSI следует использовать функцию [ksSetSpcPerformanceName](kssetspcperformancename.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |