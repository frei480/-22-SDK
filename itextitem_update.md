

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Текст ](bb2377713.md) > [Интерфейс ITextItem ](itextitem.md) > [ITextItem - методы ](itextitem_methods.md) Update - Обновить данные компонента | Scroll [ [ [ ](itextline.md "К следующему разделу")](itextitem_methods.md "На уровень выше")](itextitem_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itextitem.md)

Синтаксис Automation:

BOOL Update();

Синтаксис COM:

HRESULT Update( [out, retval] VARIANT_BOOL* Value );

Возвращаемое значение:

| TRUE | \- обновление данных компонента прошло успешно, |
| --- | --- |
| FALSE | \- ошибка. |
  
Примечание:

Обновление данных компонента необходимо, так как многие параметры компонента взаимосвязаны и зависят от типа [ksTextItemEnum](kstextitemenum.md). Поэтому менять компоненту в строке нужно целиком.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |