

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) GetReferenceDocumentPart - Получить указатель на основную надпись или технические требования, или неуказанную шероховатость, или текущий вид, или спецификацию на листе | Scroll [ [ [ ](getreferencedocumentpartex.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](getstampcolumntext.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](getreferencedocumentpart_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetReferenceDocumentPart](ksdocument2d_ksgetreferencedocumentpart.md).

Синтаксис:

reference GetReferenceDocumentPart (unsigned char t);

Входной параметр:

| t | \- [Тип объекта оформления чертежа](sheetobjtypes.md). |
| --- | --- |
  
Возвращаемое значение:

| указатель на объект выбранного типа | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Метод предназначен для использования в листе чертежа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |