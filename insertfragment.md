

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) InsertFragment - Вставить фрагмент в документ | Scroll [ [ [ ](ksinsertfragmentex.md "К следующему разделу")](frags_fncts.md "На уровень выше")](fragmentdefinitionw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_rab_s_frw_example.md)

Замечание:

Функция устарела, рекомендуется использовать вместо нее функцию [ksInsertFragmentEx](ksinsertfragmentex.md).

Аналог данной функции при использовании Automation - метод [ksFragment::ksInsertFragment](ksfragment_ksinsertfragment.md).

Синтаксис:

reference InsertFragment (reference p,

unsigned char currentLayer,

PlacementParam * par);

Входные параметры:

| p | \- указатель на фрагмент, |
| --- | --- |
| curentLayer | \- тип размещения объектов фрагмента по слоям: 0 - на "свои" слои, 1- на текущий слой, |
| par | \- указатель на [структуру параметров привязки](structplacementparam.md) |
  
Возвращаемое значение:

| указатель на вставку фрагмента | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |