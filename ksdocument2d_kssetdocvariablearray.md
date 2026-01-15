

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Параметрические переменные ](bt1744101.md) ksSetDocVariableArray - Заменить значения и, если нужно, комментарии у параметрических переменных графического документа или вставки фрагмента | Scroll [ [ [ ](bt1730260.md "К следующему разделу")](bt1744101.md "На уровень выше")](ksdocument2d_ksgetdimensionvariablename.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksSetDocVariableArray](kssetdocvariablearray.md).

Синтаксис Automation:

long ksSetDocVariableArray (long obj,

LPDISPATCH arr,

BOOL setNote);

Входные параметры:

| obj | \- указатель на документ или вставку фрагмента, |
| --- | --- |
| arr | \- указатель на динамический массив [ksDynamicArray](ksdynamicarray.md) параметрических переменных типа VARIABLE_ARR, |
| setNote | признак редактирования комментариев: 0 - комментарии не менять, 1 - комментарии менять. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также [ksVariable](ksvariable.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |