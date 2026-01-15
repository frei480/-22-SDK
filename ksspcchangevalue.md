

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


| [API экспортных функций](export_function.md) > [Функции работы с документом-спецификацией ](spc_fncts_common.md) ksSpcChangeValue - Изменить значение компонента с указанным номером в указанной колонке | Scroll [ [ [ ](ksspcchangevaluew.md "К следующему разделу")](spc_fncts_common.md "На уровень выше")](kssettuningspcstyleparamw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksspcobjectcreate_example.md)

Аналог данной функции при использовании Automation - метод [ksSpecification::ksSpcChangeValue](ksspecification_ksspcchangevalue.md).

Синтаксис:

int ksSpcChangeValue (unsigned int colNumb,

unsigned int itemNumb,

void *val,

unsigned char typeVal);

Входные параметры:

| colNumb | \- номер колонки, начиная с единицы, |
| --- | --- |
| itemNumb | \- номер компоненты, начиная с единицы, |
| val | \- указатель на значение, |
| typeVal | \- тип данных. |
  
[Типы данных...](attypes.md)

Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи.- в случае неудачи. |
  
Описание:

Функция позволяет изменить значение компонента с номером itemNumb в колонке с номером colNumb.

Если в колонке содержатся данные типа Запись, она может содержать несколько компонентов. При этом itemNumb может быть не равен 1.

Значение параметра typeVal - может лежать в интервале CHAR_ATTR_TYPE ...STRING_ATTR_TYPE (см. ltdefine.h). Если typeVal== STRING_ATTR_TYPE, то val - строка char[MAX_TEXT_LENGTH].

Функция работает в режиме создания нового или редактирования существующего объекта спецификации [ksSpcObjectCreate](ksspcobjectcreate.md); или [ksSpcObjectEdit](ksspcobjectedit.md);

.....

ksSpcChangeValue();

.....

reference spsObj = ksSpcObjectEnd();

Примечание.

При использовании Unicode следует использовать функцию [ksSpcChangeValueW](ksspcchangevaluew.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |