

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksGetEditMacroVisibleRegime - Находится ли документ или вид в режиме редактирования макроэлемента | Scroll [ [ [ ](ksgetobject2dnotifyresult.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](ksgetcurveperpendicularbyt.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [IKompasDocument2D1::EditMacroVisibleRegime](ikompasdocument2d1_editmacrovisibleregime.md).

Синтаксис:

int ksGetEditMacroVisibleRegime( reference p )

Входные параметры:

| p | \- указатель на 2D-документ или вид, 0 - текущий документ. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- включен визуальный режим редактирования макроэлемента, |
| --- | --- |
| 0 | \- обычный режим создания/редактирования объектов. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |