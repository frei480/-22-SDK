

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcIncludeReference - Добавить или изменить геометрию или линии-выноски в объекте спецификации | Scroll [ [ [ ](ksspcmassa.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksspcdoclinksclearex.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcIncludeReference](ksspecification_ksspcincludereference.md).

Синтаксис:

int ksSpcIncludeReference (reference obj, unsigned char clear);

Входные параметры:

| obj | \- группа объектов или объект вида, |
| --- | --- |
| clear | \- признак обработки существующей геометрии объекта спецификации: 0 - добавить новые объекты к существующей геометрии, 1 - удалить геометрию, 2 - очистить список линий выносок. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

Если obj == 0 и clear == 0, очищается список объектов и список линий выносок.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |