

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


| [API экспортных функций](export_function.md) > [Редактирование графических объектов ](cn1712096.md) > [Функции редактирования объектов чертежа ](draft_edit_fncts_common.md) ksGetSnapInfo - Получить текущую информацию о привязках | Scroll [ [ [ ](ksmovepointoncurve.md "К следующему разделу")](draft_edit_fncts_common.md "На уровень выше")](ksgetparametrizationparam.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис:

ISnapInfo * LIB_FUNC ksGetSnapInfo();

Возвращаемое значение:

|  | \- интерфейс информации о текущей привязке [ISnapInfo](isnapinfo.md). |
| --- | --- |
  
Примечание:

Функция позволяет получить информацию о привязке к объектам документа, сетке документа и о других типах привязки в процессах [CursorEx](cursorex.md), [PlacementEx](placementex.md).

Типы возможных привязок см. в перечислении ksSnapTypeEnum.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |