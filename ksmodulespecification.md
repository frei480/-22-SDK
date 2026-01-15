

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksModuleSpecification - Управление возможностью работы со спецификацией | Scroll [ [ [ ](kssetapplylibraryspcstyle.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksisslavespcopened.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksModuleSpecification](kompasobject_ksmodulespecification.md).

Синтаксис:

int ksModuleSpecification (unsigned char attach);

Входной параметр:

| attach | признак выполняемого действия: 1 - включить работу со спецификацией, 0 - выключить работу со спецификацией. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- если был инициирован процесс включения или отключения возможности работы со спецификацией, |
| --- | --- |
| 0 | \- в случае неудачного завершения. |
  
Примечание:

Проверить, включена или отключена работа со спецификацией, можно с помощью функции [ksIsModuleSpecificationActive](ksismodulespecificationactive.md).

5\. При использовании ANSI следует использовать функцию [ksSpcObjectCreate](ksspcobjectcreate.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |