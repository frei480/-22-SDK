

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IMultiline ](imultiline.md) > [IMultiline - свойства ](imultiline_props.md) EndStyle - Стиль линии кривой в ограничителе | Scroll [ [ [ ](imultiline_linecount.md "К следующему разделу")](imultiline_props.md "На уровень выше")](imultiline_endparameter.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultiline.md)

Тип данных: long (соответствует перечислению [ksCurveStyleEnum](kscurvestyleenum.md))

Синтаксис Automation:

| EndStyle = iObject.EndStyle( First ); | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.EndStyle( First ) = EndStyle; | Установить свойство ([* ](1.md)) |
| EndStyle = iObject.GetEndStyle( First ); | Получить свойство ([**](2.md)) |
| iObject.SetEndStyle( First, EndStyle ); | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_EndStyle( First, &EndStyle ) | Получить свойство |
| --- | --- |
| iObject->put_EndStyle( First, EndStyle ) | Установить свойство |
  
Входные параметры:

| First | \- номер ограничителя (TRUE - первая, FALSE - вторая). |
| --- | --- |
  
Примечание:

Свойство позволяет устанавливать и получать стиль линии в ограничителе.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |