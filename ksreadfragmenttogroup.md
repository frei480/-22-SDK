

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) ksReadFragmentToGroup - Вставить фрагмент россыпью во временную группу | Scroll [ [ [ ](ksreadfragmenttogroupex.md "К следующему разделу")](frags_fncts.md "На уровень выше")](ksinsertfragmentex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksreadfragmenttogroup_example.md)

Замечание:

Функция устарела, рекомендуется использовать вместо нее функцию [ksReadFragmentToGroupEx](ksreadfragmenttogroupex.md).

Аналог данной функции при использовании Automation - метод [ksFragment::ksReadFragmentToGroup](ksfragment_ksreadfragmenttogroup.md).

Синтаксис:

reference ksReadFragmentToGroup (char * fileName,

unsigned char curentLayer,

PlacementParam * par);

Входные параметры:

| fileName | \- имя фрагмента, |
| --- | --- |
| curentLayer | \- тип размещения объектов фрагмента по слоям: 0 - на "свои" слои, 1- на текущий слой, |
| par | \- указатель на [структуру параметров привязки](structplacementparam.md). |
  
Возвращаемое значение:

| указатель на временную группу | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Допускается задание имени файла следующего вида: "c:\gr\lib1.lfr|детали|литье|фланец",

где:

c:\gr\lib1.lfr - имя файла библиотеки фрагментов,

|детали|литье| - разделы, подразделы внутри библиотеки фрагментов,

фланец - имя фрагмента.

В этом случае фрагмент берется из библиотеки фрагментов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |