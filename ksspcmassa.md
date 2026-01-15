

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcMassa - Установить массу детали | Scroll [ [ [ ](ksspcmassaw.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksspcincludereference.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcMassa](ksspecification_ksspcmassa.md).

Синтаксис:

int ksSpcMassa (char * sMassa);

Выходной параметр:

| sMassa | \- строка с массой детали. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения (если в объекте существует колонка с типом Масса), |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция работает в режиме создания нового или редактирования существующего объекта спецификации.

[ksSpcObjectCreate](ksspcobjectcreate.md) или [ksSpcObjectEdit](ksspcobjectedit.md);

.....

ksSpcMassa(...);

.....

reference spsObj = ksSpcObjectEnd();

2\. При использовании Unicode следует использовать функцию [ksSpcMassaW](ksspcmassaw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |