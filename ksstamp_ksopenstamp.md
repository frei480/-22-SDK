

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Основная надпись (Интерфейс ksStamp) ](ksstamp.md) > [ksStamp - методы ](ksstamp_methods.md) ksOpenStamp - Открыть основную надпись | Scroll [ [ [ ](ksstamp_kssetstampcolumntext.md "К следующему разделу")](ksstamp_methods.md "На уровень выше")](ksstamp_ksgetstampcolumntext.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksstamp.md)

Аналог данного метода при использовании API экспортных функций - [OpenStamp](openstamp.md).

Синтаксис Automation:

long ksOpenStamp();

Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Метод действителен для чертежа и спецификации.

Операторы [ksStamp::ksColumnNumber](ksstamp_kscolumnnumber.md) и [ksStamp::ksTextLin](ksstamp_kstextline.md), вводимые между операторами [ksStamp::ksOpenStamp](ksstamp_ksopenstamp.md) и [ksStamp::ksCloseStamp](ksstamp_ksclosestamp.md), принадлежат основной надписи.

ksStamp::ksColumnNumber определяет номер ячейки, куда помещать текcт.

Номера определены в соответствии с ГОСТом на данную основную надпись.

ksStamp::ksCloseStamp возвращает указатель на штамп.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |