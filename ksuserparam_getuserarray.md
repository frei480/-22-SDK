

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Параметры, определяемые пользователем(Интерфейс ksUserParam) ](ksuserparam.md) > [ksUserParam - методы ](ksuserparam_methods.md) GetUserArray - Получить указатель на интерфейс динамического массива ksDynamicArray типа LTVARIANT_ARR | Scroll [ [ [ ](ksuserparam_init.md "К следующему разделу")](ksuserparam_methods.md "На уровень выше")](ksuserparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс…](ksuserparam.md)

Синтаксис Automation:

LPDISPATCH GetUserArray();

Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа LTVARIANT_ARR. |
| --- | --- |
  
Примечание.

Для поддержки Unicode в интерфейс [ksLtVariant](ksltvariant.md) добавлено свойство [ksLtVariant::wstrVal](ksltvariant_wstrval.md). В динамический массив для строковых данных требуется добавлять однотипные типы строковых параметров. Они должны быть или все типа ltv_WStr, или все типа ltv_Str. Это критично при работе с атрибутами.

При получении пользовательских параметров требуется использовать тот же тип, что и при записи параметров. При работе с базой данных при создании отношения с помощью функции [ksDataBaseObject::ksRChar](ksdatabaseobject_ksrchar.md) требуется в массив добавить ksLtVariant с типом ltv_Str. При использовании функции [ksDataBaseObject::ksRCharW](ksdatabaseobject_ksrcharw.md) требуется добавить ksLtVariant с типом ltv_WStr.

Смотрите также: [ksLtVariant](ksltvariant.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |