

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksIsModuleSpecificationActive - Проверить, разрешена ли работа со спецификацией | Scroll [ [ [ ](ksisslavespcopened.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksgetwidthcolumnspc.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksIsModuleSpecificationActive](kompasobject_ksismodulespecificationactive.md)

Синтаксис:

int ksIsModuleSpecificationActive();

Возвращаемое значение:

| 1 | \- работа со спецификацией разрешена, |
| --- | --- |
| 0 | \- работа со спецификацией запрещена. |
  
Примечание:

Если ksIsModuleSpecificationActive == FALSE, работа со спецификацией запрещена.

Для включения работы со спецификацией используйте функцию [ksModuleSpecification](ksmodulespecification.md). Эта же функция позволяет отключить работу со спецификацией.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |