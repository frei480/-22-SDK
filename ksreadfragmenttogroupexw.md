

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) ksReadFragmentToGroupExW - Вставить фрагмент россыпью во временную группу (Unicode) | Scroll [ [ [ ](localfragmentdefinition.md "К следующему разделу")](frags_fncts.md "На уровень выше")](ksreadfragmenttogroupex.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksFragment::ksReadFragmentToGroupEx](ksfragment_ksreadfragmenttogroupex.md).

Синтаксис:

reference LIB_FUNC ksReadFragmentToGroupExW (LPWSTR fileName,

unsigned char curentLayer,

PlacementParam * par.

unsigned char scaleProjLinesSize);

Входные параметры:

| fileName | \- имя фрагмента, |
| --- | --- |
| curentLayer | \- тип размещения объектов фрагмента по слоям: 0 - на "свои" слои, 1- на текущий слой, |
| par | \- указатель на [структуру параметров привязки](structplacementparam.md) |
| scaleProjLinesSize | \- признак масштабирования длины выносных линий размеров: 1 - выносные линии масштабируются, 0 - выносные линии не масштабируются. |
  
Возвращаемое значение:

| указатель на временную группу | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Допускается задание имени файла следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец", где

– c:\gr\lib1.lfr - имя файла библиотеки фрагментов,

– |детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

– фланец - имя фрагмента.

В этом случае фрагмент берется из библиотеки фрагментов.

2\. При использовании ANSI следует использовать функцию [ksReadFragmentToGroupEx](ksreadfragmenttogroupex.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |