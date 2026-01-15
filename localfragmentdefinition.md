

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) LocalFragmentDefinition - Начать определение локального фрагмента | Scroll [ [ [ ](localfragmentdefinitionw.md "К следующему разделу")](frags_fncts.md "На уровень выше")](ksreadfragmenttogroupexw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](func_rab_s_frw_example.md)

Аналог данной функции при использовании Automation - метод [ksFragment::ksLocalFragmentDefinition](ksfragment_kslocalfragmentdefinition.md).

Синтаксис:

int LocalFragmentDefinition(char * comment);

Входной параметр:

| comment | \- имя вставки. |
| --- | --- |
  
Возвращаемое значение:

| указатель на определение фрагмента | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Вставка ссылки на фрагмент производится с помощью функции [InsertFragment](insertfragment.md). 

2\. Все объекты вида, вводимые между функциями [LocalFragmentDefinition](localfragmentdefinition.md) и CloseLocalFragmentDefinition, принадлежат локальному фрагменту.

3\. При использовании Unicode следует использовать функцию [LocalFragmentDefinitionW](localfragmentdefinitionw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |