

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcVisible - Установить признак видимости компонента | Scroll [ [ [ ](ksspecificationonsheet.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksspcposition.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcVisible](ksspecification_ksspcvisible.md).

Синтаксис:

int ksSpcVisible (unsigned int colNumb,

unsigned int itemNumb,

unsigned char flagOn);

Входные параметры:

| colNumb | \- номер колонки, начиная с единицы, |
| --- | --- |
| itemNumb | \- номер компоненты, начиная с единицы, |
| flagOn | \- признак видимости компонента: 1 -включить, 0- выключить. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечания:

1\. Функция работает в режиме создания нового или редактирования существующего объекта спецификации.

2\. В случае записи в колонке может быть несколько компонент и itemNumb может быть не равен 1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |