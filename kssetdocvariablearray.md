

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Функции работы с параметрическими переменными и связями ](cm1746868.md) > [Функции параметризации и ограничений ](parametrization_fncts_common.md) ksSetDocVariableArray - Заменить значения параметрических переменных | Scroll [ [ [ ](kssetobjconstraint.md "К следующему разделу")](parametrization_fncts_common.md "На уровень выше")](ksparametrizeobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksgetdocvariablearray_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetDocVariableArray](ksdocument2d_kssetdocvariablearray.md).

Синтаксис:

int ksSetDocVariableArray (reference obj,

reference arr,

unsigned char setNote);

Входные параметры:

| obj | \- указатель на документ или вставку фрагмента, |
| --- | --- |
| arr | \- указатель на динамический массив VARIABLE_ARR, |
| setNote | признак редактирования комментариев: 0 - комментарии не менять, 1 - комментарии менять. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |