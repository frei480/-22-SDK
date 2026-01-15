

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Текстовые надписи ](bt1731191.md) ksParagraph - Начать параграф | Scroll [ [ [ ](ksdocument2d_ksreadtablefromfile.md "К следующему разделу")](bt1731191.md "На уровень выше")](ksdocument2d_ksgettextlengthfromreference.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [Paragraph](paragraph.md).

Синтаксис Automation:

long ksParagraph (LPDISPATCH param);

Входной параметр:

| param | \- указатель на интерфейс [ksParagraphParam](ksparagraphparam.md). |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Параграф - составной объект.

2\. Объекты [ksDocument2D::ksTextLine](ksdocument2d_kstextline.md), вводимые между методами [ksDocument2D::ksParagraph](ksdocument2d_ksparagraph.md) и [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md), принадлежат параграфу.

3\. Параграф может состоять из нескольких строк, строки могут состоять из нескольких компонент. Компоненты могут изменять параметры текущего шрифта.

4\. ksDocument2D::ksEndObj возвращает указатель на параграф.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |