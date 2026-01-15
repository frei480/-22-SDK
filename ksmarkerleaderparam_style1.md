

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Линия - выноска ](ch1767016.md) > [Линия - выноска для обозначения маркировки (Интерфейс ksMarkerLeaderParam) ](ksmarkerleaderparam.md) > [ksMarkerLeaderParam - свойства ](ksmarkerleaderparam_props.md) style1 - Стиль текста в знаке маркировки | Scroll [ [ [ ](ksmarkerleaderparam_style2.md "К следующему разделу")](ksmarkerleaderparam_props.md "На уровень выше")](ksmarkerleaderparam_ctext2.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmarkerleaderparam.md)

Тип данных: long

Значения свойства:

| номер системного стиля, |  |
| --- | --- |
| номер пользовательского стиля, |  |
| INDICATIN_TEXT_LINE_ARR | \- в этом случае текст задается массивом строк и стиль текста может быть указан индивидуально для каждой строки. |
  
[Системные стили текстов..](tstyles.md).

Синтаксис Automation:

| style1 = iMarkerLeaderParam.style1 | Получить свойство ([* ](1.md)) |
| --- | --- |
| iMarkerLeaderParam.style1 = style1 | Установить свойство ([* ](1.md)) |
| style1 = iMarkerLeaderParam.GetStyle1() | Получить свойство ([**](2.md)) |
| iMarkerLeaderParam.SetStyle1( style1 ) | Установить свойство ([**](2.md)) |
  
Примечание:

Если style1 = INDICATIN_TEXT_LINE_ARR, то динамический массив текстов - типа TEXT_LINE_ARR. В остальных случаях - типа CHAR_STR_ARR.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |