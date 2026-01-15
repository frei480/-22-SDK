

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMark ](imark.md) > [IMark - свойства ](imark_props.md) > [Y - Координата точки привязки марки по Y ](imark_y.md) > [Интерфейс IMarkInsideForm ](imarkinsideform.md) > [IMarkInsideForm - свойства ](imarkinsideform_props.md) FormStyle - Стиль линий формы | Scroll [ [ [ ](imarkonline.md "К следующему разделу")](imarkinsideform_props.md "На уровень выше")](imarkinsideform_formheight.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarkinsideform.md)

Тип данных: long

Синтаксис Automation:

| FormStyle = iObject.FormStyle | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.FormStyle = FormStyle | Установить свойство ([* ](1.md)) |
| FormStyle = iObject.GetFormStyle() | Получить свойство ([**](2.md)) |
| iObject.SetFormStyle(FormStyle) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_FormStyle(&FormStyle) | Получить свойство |
| --- | --- |
| iObject->put_FormStyle( FormStyle) | Установить свойство |
  
Примечание:

Стиль формы позволяет задать стиль линий, используемых для отрисовки формы:

Стандартные стили [ksCurveStyleEnum](kscurvestyleenum.md), используемые для отрисовки формы марки:

| ksCSNormal | 1 | Основная, |
| --- | --- | --- |
| ksCSThin | 2 | Тонкая, |
| ksCSAxial | 3 | Осевая. |
  
Допустимо задавать и другие стили, в том числе и пользовательские.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |