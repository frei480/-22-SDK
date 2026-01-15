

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcCountW - Установить количество деталей для определенного исполнения (Unicode) | Scroll [ [ [ ](ksspcdoclinksclear.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](ksspccount.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcCount](ksspecification_ksspccount.md).

Синтаксис:

int ksSpcCountW (unsigned char ispoln, LPWSTR sCount);

Входные параметры:

| ispoln | \- номер исполнения, начиная с 1, |
| --- | --- |
| sCount | \- количество деталей. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения (если в объекте существует колонка с типом Количество). |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Функция работает в режиме создания нового или редактирования существующего объекта спецификации.

[ksSpcObjectCreatek](ksspcobjectcreate.md) или [ksSpcObjectEdit](ksspcobjectedit.md);

.....

ksSpcCountW(...);

.....

reference spsObj = ksSpcObjectEnd();

2\. При использовании ANSI следует использовать функцию [ksSpcCount](ksspccount.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |