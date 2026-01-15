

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа со спецификацией ](spec_work.md) > [Интерфейс ISpecificationColumnStyle ](ispecificationcolumnstyle.md) > [ISpecificationColumnStyle - свойства ](ispecificationcolumnstyle_props.md) TextDown - Текст расположен в нижней части колонки | Scroll [ [ [ ](ispecificationcolumnstyle_useforsectiontitle.md "К следующему разделу")](ispecificationcolumnstyle_props.md "На уровень выше")](ispecificationcolumnstyle_stamplinkid.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ispecificationcolumnstyle.md)

Тип данных: BOOL

Синтаксис Automation:

| TextDown = iObject.TextDown | Получить свойство ([* ](1.md)) |
| --- | --- |
| TextDown = iObject.GetTextDown() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TextDown (&TextDown) | Получить свойство |
| --- | --- |
  
Значения свойства:

| TRUE | \- в колонке однострочные тексты будут располагаться в той строке, в которой кончается текст предыдущей колонки, |
| --- | --- |
| FALSE | \- тексты будут располагаться в верхней части колонки. |
  
Примечание:

1\. Чаще всего эту опцию включают при настройке колонки Количество, когда требуется, чтобы количество было записано в той строке, где заканчивается наименование.

2\. Используется только для основных колонок спецификации.

3\. Используется только для колонок, полученных у стиля спецификации [ISpecificationStyle](ispecificationstyle.md).

4\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |