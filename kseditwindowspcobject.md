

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksEditWindowSpcObject - Запустить окно редактирования для объекта спецификации, существующего в графическом документе | Scroll [ [ [ ](ksgetapplylibraryspcstyle.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksdeletespcdescription.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksEditWindowSpcObject](ksspecification_kseditwindowspcobject.md).

Синтаксис:

int ksEditWindowSpcObject (reference spcObj);

Входной параметр:

| spcObj | \- указатель на объект спецификации. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция открывает диалог редактирования для объекта спецификации, расположенного в графическом документе.

2\. Функция запускает процесс. Так как система может работать только с одним процессом, нужно завершить другие процессные функции: [Cursor](cursor.md), [Placement](placement.md), [CommandWindow](commandwindow.md), [ksEditViewObject](kseditviewobject.md), [ksCreateViewObject](kscreateviewobject.md);

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |