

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с фрагментами и библиотеками фрагментов ](cm1731223.md) > [Функции работы с фрагментами ](frags_fncts_common.md) > [Фрагменты ](frags_fncts.md) LocalFragmentDefinitionW - Начать определение локального фрагмента (Unicode) | Scroll [ [ [ ](writefragment.md "К следующему разделу")](frags_fncts.md "На уровень выше")](localfragmentdefinition.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksFragment::ksLocalFragmentDefinition](ksfragment_kslocalfragmentdefinition.md).

Синтаксис:

int LIB_FUNC LocalFragmentDefinitionW( LPWSTR comment);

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

3\. При использовании ANSI следует использовать функцию [LocalFragmentDefinition](localfragmentdefinition.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |